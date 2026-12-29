# Projeção de Receitas

**Site:** https://rodsantosmartins.github.io/Projecao-Receitas-RPE/

Painel com a projeção de royalties e participação especial (PE) do Estado do Rio de Janeiro de 2027 a 2057:

- **Projeção**: receita por ano, realizada desde 2010 e projetada até 2057, com variação de Brent, câmbio e produção e escolha da versão do modelo (original ou alternativa).
- **Receita recorrente**: parte da receita de 2027 a 2057 que se mantém mesmo com o barril em preço baixo, calculada até 2031 e com parcela fixa depois.
- **Produção**: guia de acesso restrito, com senha. Os dados vão cifrados na página.
- **Destinações**: caminho da receita bruta ao Rioprevidência, receita por mês e divisão mensal de 2027 a 2030, com exportação em Excel.
- **Premissas**: Brent realizado e projetado, câmbio e receita de 2027 para cada par de Brent e câmbio.
- **Metodologia**: texto dos dois modelos, que acompanha a versão e o cenário escolhidos, com nota metodológica e relatório gerencial em PDF.

O menu **Outros painéis**, no cabeçalho, leva aos painéis do [Brent de equilíbrio do Rioprevidência](https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/), do [Petróleo em Disputa](https://rodsantosmartins.github.io/Petroleo-em-disputa/) e da [Securitização de Royalties](https://rodsantosmartins.github.io/Securitizacao-Delaware/).

**Autores:** Rodrigo Martins e Sarah Toledo.

Projeção preliminar, sujeita a revisão.

## Como publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`, e salve.
2. O endereço do site aparece na mesma página depois de um ou dois minutos.

## Observações

- O site é um único arquivo HTML, com os dados dentro dele. Nenhum servidor é necessário. Os relatórios em PDF usam a biblioteca pdfmake, carregada da internet no primeiro uso.
- Para atualizar, substitua o `index.html` pela nova versão e, no `CITATION.cff`, atualize `version` e `date-released`.

## Fontes

ANP (PAP 2026, BAR 2024, previsão de produção 2025 a 2029 e relatórios trimestrais de PE), EIA, contratos futuros de Brent (Investing.com) Ipeadata e Banco Central (Focus, câmbio e IPCA).

## Como citar

MARTINS, Rodrigo; TOLEDO, Sarah. *Projeção de Receitas*: royalties e participação especial do Estado do Rio de Janeiro até 2057. Versão 55. Rio de Janeiro, 2026. Disponível em: https://rodsantosmartins.github.io/Projecao-Receitas-RPE/. Acesso em: dd mmm. aaaa.

## Licença

Conteúdo licenciado sob a [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Pode ser copiado, adaptado e redistribuído, inclusive para fins comerciais, desde que seja citada a autoria (Rodrigo Martins e Sarah Toledo) e indicado se houve alterações. Veja o arquivo `LICENSE`.
