# Aplicativo web de monitoramento de energia — IFCE Campus Pecém

## O que esta versão entrega
- Interface responsiva para celular Android e computador.
- PWA (Progressive Web App): pode ser instalado a partir do navegador após publicação em HTTPS.
- Ícones 192×192 e 512×512, manifesto e service worker para recursos básicos offline.
- Botão de instalação aparece quando o navegador oferece a instalação; em outros casos, as instruções ficam no próprio botão.
- Sem login. Os dados continuam 100% simulados.

## Como testar no computador
1. Extraia todo o ZIP para uma pasta.
2. Abra `index.html` para ver a interface. Algumas funções PWA, como instalação e cache offline, não funcionam abrindo o arquivo diretamente.
3. Para testar a instalação localmente, rode um servidor HTTP na pasta (por exemplo, `python -m http.server 8000`) e abra `http://localhost:8000` no Chrome ou Edge.

## Como instalar no Android
1. Publique a pasta inteira em um endereço HTTPS, por exemplo usando GitHub Pages ou Netlify.
2. Abra o link publicado no Chrome no Android.
3. Use o botão **Instalar aplicativo**, se aparecer. Alternativamente, abra o menu ⋮ do Chrome e toque em **Instalar app** ou **Adicionar à tela inicial** (o nome varia conforme navegador/dispositivo).
4. Confirme a instalação. O ícone ficará na tela inicial e abrirá em uma janela própria.
5. Para alertas do sistema, toque em **Ativar notificações** e permita a autorização quando solicitada. O painel interno de alertas funciona separadamente.

## Como instalar no computador (Windows, macOS ou Linux)
1. Abra o endereço HTTPS publicado no Chrome ou Edge.
2. Clique em **Instalar aplicativo** dentro da página, se disponível, ou no ícone de instalação na barra de endereço/menu do navegador.
3. Confirme. O app aparecerá como janela própria e poderá ser aberto pelo menu de aplicativos do sistema.
4. Se a opção não aparecer, atualize o navegador e confirme que o site está em HTTPS e que `manifest.webmanifest`, ícones e `sw.js` estão acessíveis.

## Como publicar gratuitamente pelo GitHub Pages
1. Entre/crie uma conta em GitHub e crie um repositório público, por exemplo `ifce-monitoramento`.
2. Envie todos os arquivos e a pasta `icons` para a raiz do repositório — não envie apenas o `index.html`.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e `/ (root)`, e salve.
5. Aguarde o endereço HTTPS aparecer na tela do Pages. Abra esse endereço no computador e no celular.
6. Compartilhe o link com colegas e professores.

## Limitações importantes
- Este pacote é um PWA, não um APK Android nem um instalador `.exe`. A instalação é feita pelo navegador e não exige loja de aplicativos.
- Para publicar na internet é necessário criar a conta/hospedagem e enviar os arquivos; este pacote não foi publicado automaticamente.
- Os dados são simulados e os relatórios de períodos longos são projeções. Não usar para controle operacional.
- Notificações push quando o aplicativo estiver totalmente fechado exigem backend e serviço push; a permissão do navegador sozinha não garante entrega em segundo plano.
- A versão atual não comanda dispositivos físicos nem integra os ESP32. Isso requer API segura, autenticação para os equipamentos e validação elétrica.


## Nova seção solar fotovoltaica
O dashboard agora apresenta os projetos CAR PORT, Bloco D e Bloco E, com quantitativos, módulos, inversores, strings e orientações documentados nos PDFs fornecidos. Também inclui a planta de interligação/malha de aterramento enviada como imagem.
- CAR PORT: 15 módulos PHONO SOLAR de 450 Wp = 6,75 kWp; inversor SOFAR 5KTLM-G2 de 5 kW; strings de 7 e 8 módulos.
- Bloco D: 277 módulos RISEN de 450 Wp = 124,65 kWp; dois inversores SOFAR 60000TL (153 módulos no conjunto Sul e 124 no Norte).
- Bloco E: 277 módulos RISEN de 450 Wp = 124,65 kWp; dois inversores SOFAR 60000TL (153 módulos no Norte e 124 no Sul).
- Total de projeto: 569 módulos, 256,05 kWp de potência nominal CC e 245 kW de potência nominal CA dos inversores.

A potência em kWp é capacidade nominal de pico, não geração real em kWh. A geração e a economia efetivas dependem de telemetria dos inversores e dados operacionais. Não há comunicação com inversores neste protótipo.
