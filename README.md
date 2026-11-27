# BRS · assets oficiais

<img src="logo/brs-256.png" width="128" height="128" alt="Logo oficial BRS, verde com duas curvas lima">

Assets do **BRS (Brazilian Real Stablecoin)**, emitido pela
[Nora Finance](https://www.nora.finance), para carteiras, exploradores,
agregadores e materiais de marca.

## Contratos em mainnet

| Rede | chainId EVM | Contrato / mint |
|---|---:|---|
| Ethereum | 1 | [`0x0000006238e3C7797Ae71827da303560bae1B125`](https://etherscan.io/token/0x0000006238e3C7797Ae71827da303560bae1B125) |
| Base | 8453 | [`0x0000006238e3C7797Ae71827da303560bae1B125`](https://basescan.org/token/0x0000006238e3C7797Ae71827da303560bae1B125) |
| Polygon PoS | 137 | [`0x0000006238e3C7797Ae71827da303560bae1B125`](https://polygonscan.com/token/0x0000006238e3C7797Ae71827da303560bae1B125) |
| Optimism | 10 | [`0x0000006238e3C7797Ae71827da303560bae1B125`](https://optimistic.etherscan.io/token/0x0000006238e3C7797Ae71827da303560bae1B125) |
| Solana | Não se aplica | [`BRSxQRUaGswjLs7ewcH7uXj3r7SgmfKSSLLXyCKHZtUo`](https://solscan.io/token/BRSxQRUaGswjLs7ewcH7uXj3r7SgmfKSSLLXyCKHZtUo) |

**6 decimais** nas cinco redes. Endereços conforme a
[documentação oficial](https://www.nora.finance/docs/integrate/core-concepts/brs-token).
Polygon conferido por leitura on-chain em 27/09/2026 e Optimism conferido por
leitura on-chain e Sourcify em 27/11/2026: chainId, bytecode, nome, símbolo e
decimais. A lista estruturada está em [contracts.json](contracts.json).

## Token list

[brs.tokenlist.json](brs.tokenlist.json), versão **1.2.0**, segue o schema
[Uniswap Token Lists](https://github.com/Uniswap/token-lists/blob/main/src/tokenlist.schema.json)
e inclui Ethereum, Base, Polygon e Optimism. O mint Solana consta acima e em `contracts.json`;
não faz parte da lista EVM.

URL para integração:

```text
https://raw.githubusercontent.com/Nora-Finance/brs-assets/main/brs.tokenlist.json
```

Ao alterar a lista, atualize `timestamp` e `version` conforme o versionamento do
padrão. Adicionar uma rede incrementa a versão minor. A publicação desta lista
não cadastra automaticamente o token em serviços de terceiros.

## Logos e materiais

Este pacote usa o **kit oficial de 20/09/2026**, com duas curvas ao redor das
letras. A variante principal tem círculo verde e marca lima. A versão anterior,
com barras radiais, permanece apenas no histórico Git.

| Uso | Arquivo / pasta |
|---|---|
| Logo vetorial principal | [logo/brs.svg](logo/brs.svg) |
| Carteiras e token list | [logo/brs-256.png](logo/brs-256.png) |
| 200 px | [logo/brs-200.png](logo/brs-200.png) |
| Ícones compactos | [64 px](logo/brs-64.png), [32 px](logo/brs-32.png) |
| Alta resolução | [512 px](logo/brs-512.png), [1024 px](logo/brs-1024.png), [2048 px](logo/brs-2048.png) |
| Todas as variantes, tamanhos e favicons | [logo/kit/](logo/kit/) |
| Vetores coloridos e monocromáticos | [logo/svg/](logo/svg/), [logo/pdf/](logo/pdf/) |
| Moedas 3D, PNG transparente e WebP | [coins/](coins/) |
| Paleta | [colors/paleta.json](colors/paleta.json), [colors/paleta.gpl](colors/paleta.gpl) |

As URLs anteriores de `logo/brs-*.png` e `logo/kit/` continuam disponíveis com
a identidade atual. As variantes `brs-icone-lima-*` mantêm o fundo lima.
PNG de 200 px e os arquivos de compatibilidade de 1254 px foram renderizados
diretamente do SVG oficial. As demais imagens são cópias exatas do kit.

Para `wallet_watchAsset`, use a imagem:

```text
https://raw.githubusercontent.com/Nora-Finance/brs-assets/main/logo/brs-256.png
```

## Aplicação e integridade

Preserve proporções, as duas curvas e a área livre de pelo menos a espessura
de uma curva. Verde **#003C2F**, lima **#E3FF63**, branco e preto. Prefira os
vetores para impressão. Moedas 3D são ilustrações raster, sem modelo 3D editável.

[manifest.json](manifest.json) registra origem, método e SHA-256 de cada asset.
Confira os arquivos com `sha256sum -c SHA256SUMS`.

## Uso da marca

Marca e logo são propriedade da Nora Finance. Uso permitido para exibir o BRS
em carteiras, exploradores, agregadores e integrações. Não altere a identidade
nem use os arquivos para sugerir uma parceria ou endosso inexistente.

Identidade institucional: [Nora-Finance/nora-assets](https://github.com/Nora-Finance/nora-assets).
