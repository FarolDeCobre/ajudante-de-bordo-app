# Ajudante de bordo • Sal & Pólvora

**Painel independente para quem joga pelo aplicativo oficial do Sal & Pólvora instalado no Windows. Uma conta, um capitão.** A edição para Windows não acompanha o jogo pelo navegador.

[**Baixar o instalador para Windows x64**](https://github.com/FelizardLuan/ajudante-de-bordo-app/releases/latest/download/Ajudante-de-Bordo-App-1.0.0-x64.msi) · [Manual completo](https://github.com/FelizardLuan/ajudante-de-bordo-app/releases/latest/download/Manual.html) · [Versões](https://github.com/FelizardLuan/ajudante-de-bordo-app/releases)

## Como começar

1. Use Windows 10 ou 11 de 64 bits e .NET Framework 4.8. Baixe o arquivo **Ajudante-de-Bordo-App-1.0.0-x64.msi** na página da versão. O instalador não possui assinatura digital. Confira a origem e o SHA-256 antes de executar.
2. Clique em **Instalar**. Abra **Ajudante de bordo - App Windows** pelo menu Iniciar ou pela Área de Trabalho.
3. Abra o aplicativo oficial do jogo em português, entre na sua conta e deixe a barra do capitão visível. O ajudante procura a instalação padrão em `%LOCALAPPDATA%\Programs\SalEPolvora\SalEPolvora.exe`.
4. Aguarde o nome aparecer na aba **Agora**. O painel fica vinculado ao primeiro capitão detectado. A leitura pausa ao detectar outro nome ou mais de uma janela do jogo.

O painel se baseia nas informações que o aplicativo mostra ao Windows. Ele não clica no jogo nem comanda o navio. Não precisa de ChatGPT, extensão de navegador, senha do jogo nem importação de arquivos.

## O que dá para acompanhar

| Abas | Para que servem |
| --- | --- |
| Agora, Drops e Ritmo | XP, ouro, recursos por hora, ondas, lances de fundo e eventos |
| Papagaio e Avisos | Últimos 100 anúncios observados e avisos das últimas 3 viagens |
| Caderno, Bônus e Relíquias | Coleções, itens faltantes, efeitos e acompanhamento de mapas |
| Viagens | Histórico de três dias pela data da partida, detalhes de cada viagem e exportação CSV |
| Estoque | Armazém, cofre, correio e baú por categoria |
| Filas e Obras | Produção, prazos, histórico de ofícios e construções, calculadora de custos |
| Telegram e Ajustes | Notificações opcionais, resumos de viagem e alertas locais |

**No mar**, deixe o chat em Sistema se quiser acompanhar a prévia de materiais e os blocos de cinco minutos. **Na volta**, mantenha a tela Retorno ao porto aberta por alguns segundos. O painel soma a carga na chegada e as entregas do mercante, substitui a prévia e recalcula as médias pela duração da viagem. O ouro do cabeçalho já inclui o do mercante.

O resumo final pode ser lido com o chat em outra aba. Se a tela de retorno não for lida em 30 segundos, o painel mostra o resultado observado como parcial. Mudanças nas telas do jogo podem afetar a leitura.

## Telegram opcional

1. No Telegram, abra o [BotFather oficial](https://t.me/BotFather), envie `/newbot` e escolha um nome e um usuário disponível terminado em `bot`. Crie um bot exclusivo para o Ajudante.
2. No painel, abra **Telegram → Copiar código**.
3. Abra a conversa privada com **o bot que você criou**, toque em **Iniciar** e envie a ele apenas o código que começa com `bordo-`.
4. Volte ao BotFather, copie o token de acesso e cole no campo protegido do Ajudante. Clique em **Vincular chat** e aguarde a confirmação.
5. Marque **Ativar Telegram**, selecione os avisos, clique em **Salvar** e depois em **Enviar teste**. Confira a mensagem no celular.

**Guarde o token em segredo.** Não o envie ao bot, a outros jogadores, ao suporte nem em capturas de tela. Se ele vazar, revogue-o no BotFather e refaça o vínculo. Se o código não for encontrado, confira a conversa, envie o código atual novamente e cole o token de novo.

Você pode receber avisos de eventos, Papagaio, produção, obras, encontros e níveis do capitão a cada cinco níveis. O resumo automático é enviado para saídas de **uma hora ou mais**. As mais curtas ficam no histórico.

## Uso e privacidade

- Deixe o jogo sem minimizar. O Ajudante pode ser minimizado para a bandeja. Dê dois cliques na bússola para restaurar. Fechar no X interrompe a leitura.
- Para atualizar estoque e coleções, abra as respectivas telas do jogo e aguarde a leitura em cada página. Consulte **Manual** no topo do painel para ver todas as instruções.
- Dados locais em `%LOCALAPPDATA%\BordoComunidade\dados`. O Windows protege o vínculo do Telegram no seu perfil. Não publique o diário nem compartilhe essa pasta.
- O Telegram começa desativado. O vínculo consulta mensagens recentes do seu bot para encontrar o código. Se ativado, o painel envia ao Telegram os alertas escolhidos e dados da viagem. Use **Desvincular** para remover o vínculo ativo e os avisos pendentes.
- Para atualizar, feche o Ajudante e execute o novo instalador. Remova em **Configurações → Aplicativos → Aplicativos instalados**. O histórico local é preservado.

## Versão 1.0.0

SHA-256 do instalador

```text
AA2A6032045860127695718418372350D0E6675A8666AF2BBEC0AA2A412425F3
```

Distribuição do aplicativo e do manual. Os arquivos automáticos de código-fonte do GitHub contêm o material deste repositório. Para instalar, escolha o arquivo **.msi**.

Projeto independente da comunidade. Inspiração no [Ajudante de matheuschi para navegador](https://github.com/matheuschi/ajudante-sal-e-polvora). [Documentação do Telegram](https://core.telegram.org/bots/tutorial#obtain-your-bot-token).
