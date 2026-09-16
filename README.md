# BRS — assets oficiais

Logo e token list do **BRS (Brazilian Real Stablecoin)**, emitido pela
[Nora Finance](https://nora.finance), para consumo por carteiras, DEXs,
exploradores e agregadores.

## Contratos

| Rede | chainId | Endereço |
|---|---|---|
| Ethereum | 1 | `0x0000006238e3C7797Ae71827da303560bae1B125` |
| Base | 8453 | `0x0000006238e3C7797Ae71827da303560bae1B125` |
| Solana | — | `BRSxQRUaGswjLs7ewcH7uXj3r7SgmfKSSLLXyCKHZtUo` |

`decimals` é **6** nas três redes. Conferido on-chain — não copiar de outra fonte.

## Token list

Padrão [tokenlists.org](https://tokenlists.org), validado contra o schema oficial
`@uniswap/token-lists`:

```
https://raw.githubusercontent.com/Nora-Finance/brs-assets/main/brs.tokenlist.json
```

Consumida automaticamente por agregadores que suportam o padrão (Li.Fi, Safe e
outros). Ao alterar, subir a `version` conforme semver — consumidores usam esse
campo para decidir se recarregam a lista.

## Logo

```
logo/brs-256.png   256×256   uso geral, token list, MetaMask
logo/brs-200.png   200×200   CoinGecko
logo/brs-64.png     64×64    exploradores de bloco
logo/brs-32.png     32×32    listas compactas, favicon
logo/kit/                    kit original em todos os tamanhos (PNG e WebP)
```

Variante **lima**, do kit oficial da marca. Ela carrega o próprio fundo, o que
mantém a legibilidade em tema claro e escuro — as variantes preta e branca têm
fundo transparente e desaparecem em um dos dois temas.

## Uso

Para adicionar o BRS a uma carteira direto do site, usar `wallet_watchAsset`
(EIP-747) apontando `image` para `logo/brs-256.png`.

## Licença

Marca e logo são propriedade da Nora Finance. Uso permitido para exibir o BRS em
carteiras, exploradores e agregadores.
