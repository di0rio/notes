---
title: 8 dos meus 14 clipes abriam quebrados, e era o tamanho do arquivo
description: o Instant Replay da NVIDIA salvava clipes de Valorant com o começo borrado. como a minha primeira varredura me enganou, a conta que apontou pra um buffer dando a volta e a ferramenta que saiu disso
date: 2026-12-23
---

# 8 dos meus 14 clipes abriam quebrados, e era o tamanho do arquivo

## tl;dr

eu tinha 14 clipes de Valorant salvos pelo Instant Replay do NVIDIA App, e 8 abriam cinza, verdes ou borrados. o estrago era sempre um bloco só, no começo, de 7 a 26 segundos. medindo todos os clipes da máquina, os que tinham até 850 MiB de vídeo tavam bons e os que tinham 874 MiB ou mais tavam ruins. a leitura mais simples é um **buffer circular de 900 MB que dá a volta e escreve por cima do começo**. disso saiu o [clipfix](https://github.com/di0rio/clipfix), que acha o trecho ruim e corta fora sem re-encodar.

## o arquivo parecia inteiro

o `ffprobe` abria os 14 com a duração certa. só que, na hora de decodificar tudo, um clipe bom dava 0 erros e um ruim dava umas 21.600 linhas disso:

```text
no frame!
Invalid data found
reference count overflow
```

fui olhar os bytes, numa sessão com o Claude Code. num MP4 com H.264, cada frame vem com 4 bytes dizendo o tamanho e depois o conteúdo. nos clipes ruins o tamanho tava **sempre certo**. o byte seguinte, que diz que tipo de frame é aquele, era lixo: `0xD9`, um valor que nem é permitido ali.

ou seja, o arquivo foi montado direitinho em volta de um conteúdo que já tava quebrado.

## a primeira varredura me enganou

pra saber o tamanho do estrago, a primeira varredura olhava só esse byte: se o valor fosse possível, o frame contava como bom. o resultado foi um estrago espalhado, com 284 buracos.

só que lixo aleatório acerta um valor possível umas **11% das vezes**. os "frames bons" no meio do estrago eram sorte.

com uma checagem mais rígida, os 284 buracos viraram um bloco por clipe:

| clipe | frames corrompidos | até onde vai |
| --- | --- | --- |
| 27/11 21:52 | 421 de 6019 | 7,0 s |
| 29/11 00:45 | 1545 de 6003 | 25,8 s |
| 12/12 12:21 | 1570 de 6029 | 26,2 s |
| 12/12 12:43 | 860 de 6007 | 14,3 s |

os outros quatro são iguais: um bloco contínuo no começo e tudo intacto depois.

isso mudou o que dava pra fazer. com buraquinhos espalhados, daria pra tentar inventar os frames do meio a partir dos vizinhos. com 26 segundos seguidos faltando, não tem vizinho.

## a conta que explicou

no dia seguinte medi os 28 clipes da máquina, com o replay configurado em 100 segundos:

- 15 clipes tinham até 850 MiB de vídeo. todos limpos;
- 13 tinham 874 MiB ou mais. todos corrompidos;
- nesses 13, a parte boa tinha sempre de 853 a 858 MiB, com 2 segundos de estrago ou com 26.

900 MB são 858,3 MiB.

e o lixo tinha dono. os bytes ruins eram **frames mais novos do mesmo clipe**, sempre a uns 858 MiB de distância. em 3 clipes que eu conferi de 1 em 1 KiB, pelo menos 98,2% do lixo tinha uma cópia mais pra frente no arquivo.

é o que acontece quando um buffer circular de 900 MB fica pequeno: ele dá a volta e grava o fim do replay em cima do começo. os meus clipes têm uns 93 Mbps, então 100 segundos dão perto de 1,16 GB. não cabe.

a NVIDIA não confirmou nada disso, e eu não sei se o tamanho do buffer muda com a configuração. pela conta, 100 segundos só cabem até uns 72 Mbps.

## o que dá pra salvar

o começo original foi sobrescrito, então ele não volta. o que dá é cortar no primeiro keyframe limpo, que é um frame que abre sozinho, sem depender dos anteriores. e cortar copiando, sem re-encodar, pra o resto ficar com a qualidade que tinha.

a primeira versão do clipfix era um script em Python e levava 1,84 s por clipe, quase tudo esperando o `ffprobe`. a versão em Rust lê as tabelas do MP4 direto e leva **0,17 s** num clipe de 1,1 GB:

```text
$ clipfix scan "D:\Clips"
D:\Clips\a.mp4: h264, 6003 packets, 1545 corrupted
  corrupted 0.00s .. 8.55s
  corrupted 8.62s .. 25.78s
  clean segment 26.00s .. end
```

aquele pulo de 8,55 pra 8,62 são 3 frames bons de verdade, perdidos no meio do lixo. mas um ou dois frames "bons" cercados de lixo quase sempre são sorte, então o `scan` conta eles como ruins:

```rust
// src/scan.rs
for (bad, range) in runs.iter().skip(1).take(runs.len().saturating_sub(2)) {
    if !bad && range.len() <= ISLAND {
        for s in &mut report.samples[range.clone()] {
            s.bad = true;
        }
    }
}
```

testado com lixo aleatório, ele pega 99,87% em H.264 e 99,91% em HEVC. nos 6 clipes limpos, nenhum alarme falso.

## o que ainda falta

entre o fim do lixo e o primeiro keyframe limpo sobram alguns frames inteiros, até uns 0,5 s por clipe, que não abrem porque dependem de uma imagem que já era. tenho um script de pesquisa que reconstrói parte disso. em 12 dos 13 clipes a imagem ficou reconhecível, mas com rasgos, então ele não entrou na ferramenta.

o `refill` preenche o buraco com outra gravação do mesmo momento, tipo o replay do próprio Valorant. passou no teste com um clipe bom que eu apaguei de propósito. falta testar com o replay de um clipe que corrompeu de verdade.

## o que eu levo disso

- **checagem frouxa inventa padrão.** 11% de acerto por sorte bastou pra quebrar os blocos em 284 buracos;
- **medir os clipes bons também.** a causa só apareceu quando os 15 limpos entraram na conta;
- **ver onde o tempo vai antes de reescrever.** o lento não era o Python, era chamar o `ffprobe`.

todas as medições, passo a passo, tão no [`docs/HISTORICO.md`](https://github.com/di0rio/clipfix/blob/main/docs/HISTORICO.md) do repositório.
