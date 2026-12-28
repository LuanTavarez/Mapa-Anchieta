# Mapa Anchieta Volkswagen

Mapa e GPS da Planta Anchieta: diga onde você está, escolha o destino e siga a rota segura, a pé (faixas verdes e travessias zebradas) ou de veículo (ruas internas, 20 km/h).

Idealização e conteúdo: Luan Tavarez · Técnico em Segurança do Trabalho.
Ferramenta de apoio à Segurança do Trabalho. Não é um canal oficial da Volkswagen.

## Como usar

- **Na primeira vez**, um tour rápido mostra cada botão (dá para repetir pelo menu ☰ › Como usar › ▶ Tour guiado).
- **Andar:** toque (no celular) ou clique (no computador) em qualquer ponto do mapa e o boneco vai sozinho até lá pelas faixas verdes e travessias zebradas. Se um veículo estiver no caminho, ele espera passar.
- **Rotas a pé:** seguem as faixas verdes e as travessias zebradas e não cortam caminho por dentro dos galpões. Onde não há faixa verde, a rota vai pela lateral da rua e aparece em laranja, com aviso na tela. Para prédios sem entrada marcada, a rota leva ao lado do prédio mais perto de você.
- **Rastrear meu caminho:** menu ☰ › 🛰️ Rastrear meu caminho. O GPS fica ligado, a tela não apaga e o trajeto aparece em roxo no mapa e no mapa grande, com distância e tempo. Fica salvo só no celular (continua depois de fechar e abrir). Com a tela desligada ou em outro app o navegador pausa o GPS, e esse trecho fica em branco.
- **GPS mais estável:** cada leitura do celular pesa conforme a precisão dela; saltos impossíveis (comuns perto de prédios) são descartados; entre uma leitura e outra o boneco desliza em vez de pular; a pé, um ponto que cai na rua é puxado para a faixa verde ao lado. A bolinha no botão ◎ mostra o sinal (verde, amarelo, vermelho, cinza = sem sinal) e, ao começar uma rota pelo GPS, o mapa espera alguns segundos por uma leitura precisa.
- **Bússola do celular:** com o GPS ligado e parado, o feixe azul mostra para onde o celular aponta e o mapa gira junto, para bater com o que está à sua frente (o botão 🧭 deixa o norte fixo para cima).
- **Arrastar o mapa:** arraste com um dedo (ou com o mouse) para olhar em volta, com o mesmo giro e zoom da tela. O botão **⌖ Voltar para mim** (ou ◎) volta a seguir você; andar com o controle também volta.
- **Direção e zoom:** o mapa fica com o norte real para cima, como nos apps de mapa, e durante a rota gira na direção do caminho (botão 🧭 troca). Para afastar ou aproximar, junte ou afaste dois dedos no mapa (no computador, use a rodinha do mouse). O botão ◎ volta ao zoom normal.
- **Andar à mão:** no celular, arraste o controle redondo (de leve anda devagar, até a borda anda rápido); no computador, setas ou W A S D (Shift apressa).
- **🏭 Conhecendo a planta** (na tela inicial e no menu ☰): o que tem em cada Ala, por andar, e os telefones úteis. Tudo também aparece na 🔍 busca (ex.: *restaurante*, *bombeiro*, *casa de máquinas*).
- A ajuda (**Como usar o mapa**) tem as abas **📱 No celular** e **💻 No computador** e já abre na certa para o aparelho.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O mapa inteiro. Sozinho, já funciona. |
| `manifest.webmanifest`, `icone-*.png` | Deixam instalar como app na tela inicial do celular. |
| `sw.js` | Guarda o mapa no celular para abrir mesmo sem internet. |

## Como colocar no ar (GitHub Pages, grátis)

1. No GitHub: **New repository** → nome `Mapa-Anchieta` → **Public** → **Create repository**.
2. Clique em **uploading an existing file**, arraste todos os arquivos desta pasta e clique em **Commit changes**.
3. **Settings** → **Pages** → em *Branch*, escolha `main` e `/ (root)` → **Save**.
4. Em 1 ou 2 minutos o mapa abre em **https://luantavarez.github.io/Mapa-Anchieta/**

O GPS do celular só funciona por um endereço `https://`, por isso o mapa precisa estar publicado.
A página pede aos buscadores para não indexá-la: quem usa chega pelo link ou pelo QR Code.

## Passar para os colegas

Abra o mapa pelo link e toque em **Compartilhar com colegas**: aparecem o QR Code, o link, o botão do WhatsApp e o **Cartaz A4** para imprimir, sempre com o endereço certo.
