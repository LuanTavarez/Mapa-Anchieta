# Mapa Anchieta Volkswagen

Mapa e GPS da Planta Anchieta: diga onde você está, escolha o destino e siga a rota segura, a pé (faixas verdes e travessias zebradas) ou de veículo (ruas internas, 20 km/h).

Idealização e conteúdo: Luan Tavarez · Técnico em Segurança do Trabalho.
Ferramenta de apoio à Segurança do Trabalho. Não é um canal oficial da Volkswagen.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O mapa inteiro. Sozinho, já funciona. |
| `manifest.webmanifest`, `icone-*.png` | Deixam instalar como app na tela inicial do celular. |
| `sw.js` | Guarda o mapa no celular para abrir mesmo sem internet. |

## Como colocar no ar (GitHub Pages, grátis)

1. No GitHub: **New repository** → nome `mapa-anchieta` → **Public** → **Create repository**.
2. Clique em **uploading an existing file**, arraste todos os arquivos desta pasta e clique em **Commit changes**.
3. **Settings** → **Pages** → em *Branch*, escolha `main` e `/ (root)` → **Save**.
4. Em 1 ou 2 minutos o mapa abre em **https://luantavarez.github.io/mapa-anchieta/**

O GPS do celular só funciona por um endereço `https://`, por isso o mapa precisa estar publicado.
A página pede aos buscadores para não indexá-la: quem usa chega pelo link ou pelo QR Code.

## Passar para os colegas

Abra o mapa pelo link e toque em **Compartilhar com colegas**: aparecem o QR Code, o link, o botão do WhatsApp e o **Cartaz A4** para imprimir, sempre com o endereço certo.
