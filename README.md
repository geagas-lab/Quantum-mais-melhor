# Quantum Industries · Mina mecânica

[**Código completo**](https://github.com/geagas-lab/Quantum-mais-melhor/tree/feat/mina-mecanica) · [**Baixar as alterações em ZIP**](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-Era-I-da97f789.zip) · [**Guia da oficina**](https://github.com/geagas-lab/Quantum-mais-melhor/blob/e3d28a4afb86b622a3936b52b557a02d04b56b2e/docs/ERA1_MECHANICAL.md#mina-mec%C3%A2nica)

Na Era I, a roda d’água pode mover a broca. A caçamba traz a carga até o guincho e uma esteira leva o cobre para a oficina. Escolha um dos três vídeos para acompanhar o processo.

| [01 · Peças e montagem](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-montagem.mp4) | [02 · Do cobre à esteira](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-cobre.mp4) | [03 · Três cortes por viagem](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-torre.mp4) |
|---|---|---|
| [![Guincho, cavalete e trilho na montagem da torre](capas/montagem.jpg)](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-montagem.mp4) | [![Broca trabalhando sobre um bloco de cobre](capas/cobre.jpg)](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-cobre.mp4) | [![Torre de sete blocos sobre o poço](capas/torre.jpg)](https://raw.githubusercontent.com/geagas-lab/Quantum-mais-melhor/download-mina/Mina-torre.mp4) |
| 29 s · 25,3 MB | 20 s · 15,0 MB | 23 s · 19,6 MB |

São prévias 3D em 1080p a 30 quadros por segundo. As peças e os movimentos da mina vêm dos modelos e das classes `MiningCycle` e `MiningAssembly` do mod. As vistas em corte, o terreno, a câmera, a montagem em etapas, o tempo de reprodução e os efeitos sonoros são ilustrativos.

## O que entrou na Era I

Procure **Guincho de Mineração**, **Cavalete de Mina** e **Trilho de Ponte da Mina** na aba Quantum Industries. No Códice, arraste a maquete do guincho para ver como a ponte se desloca. A broca e a caçamba fazem parte do conjunto.

| Torre | Poço | Profundidade máxima | Cortes por viagem | Trilhos | Eixos entre caixa e guincho |
|---|---|---|---|---|---|
| 3×3 | 1×1 | 12 blocos | 1 | 6 | 0 |
| 5×5 | 3×3 | 24 blocos | 2 | 10 | 1 |
| 7×7 | 5×5 | 36 blocos | 3 | 14 | 2 |

Para cada tamanho, separe um guincho, uma Caixa de Transmissão Compacta, 11 cavaletes e uma picareta de ferro, diamante ou netherita. Conecte a rotação e instale a picareta por último. A broca remove blocos do mundo. Deixe a área de escavação livre.

## Código e verificação

O [commit da mina](https://github.com/geagas-lab/Quantum-mais-melhor/commit/e3d28a4afb86b622a3936b52b557a02d04b56b2e) inclui a base do [PR #113 do Quantum Industries](https://github.com/Vizinho-hn/Quantum-Industries/pull/113). O ZIP reúne os 66 arquivos alterados, o patch Git e o guia `ALTERACOES-MINA.md`. Para usar a atualização no jogo é necessário compilar o mod. Os JARs anteriores não incluem a mina.

No Linux com Java 25, a compilação, a verificação mecânica e os 181 testes Python passaram. Ainda faltam o teste em um mundo, as capturas com `hideGui = true` e a inspeção visual no Blockbench e no Blender. Consulte as [somas SHA-256](SHA256SUMS) para conferir os downloads.
