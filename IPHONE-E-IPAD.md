# Tocaí no iPhone e no iPad

O app requer iOS ou iPadOS 16.0 ou mais recente. Ele toca músicas do Tocaí no Windows ou Android, guarda playlists offline, mostra letras, reproduz karaokês MP4 e participa de ouvir junto e controle remoto. Não executa yt-dlp no iOS. A fonte precisa estar acessível na rede local para trazer novos arquivos ou conversar com outros aparelhos. As faixas já baixadas continuam disponíveis sem Wi-Fi.

## Baixar o app

Baixe o `Tocai-iOS.ipa` na [versão mais recente](../../releases/latest).

Ele vem sem assinatura da Apple. SideStore, AltStore Classic e Sideloadly assinam a instalação com a sua conta. Tocar no arquivo pelo app Arquivos não instala o Tocaí.

## Instalar com SideStore

Siga a [instalação oficial do SideStore](https://docs.sidestore.io/docs/installation/install) para preparar o app, o pareamento e a conexão exigida por ele. Depois, transfira `Tocai-iOS.ipa` para Arquivos, abra SideStore, use a opção de adicionar um app e selecione o IPA. Use a mesma conta Apple nas renovações.

Com conta gratuita, renove antes dos **7 dias** para o app continuar abrindo. Verifique a data em My Apps. O SideStore precisa manter sua própria configuração de conexão para renovar; siga o guia correspondente à versão instalada. [Limites e renovação no SideStore](https://docs.sidestore.io/docs/faq.html).

## Instalar com AltStore Classic

Instale AltServer no computador e AltStore Classic no iPhone ou iPad pelo [guia oficial](https://faq.altstore.io/altstore-classic/your-altstore). Abra **My Apps**, toque em **+** e escolha `Tocai-iOS.ipa`. Deixe o AltServer disponível para as renovações, conforme o guia. A conta gratuita também exige renovação a cada **7 dias**. Este fluxo usa AltStore Classic e sua importação de IPA.

## Instalar com Sideloadly

Baixe o [Sideloadly oficial](https://sideloadly.io/), instale os componentes que ele pedir e conecte o aparelho ao computador. Confie no computador quando o iPhone perguntar. Selecione o aparelho, arraste o IPA para a janela, informe sua conta Apple e inicie a instalação. O [FAQ do Sideloadly](https://sideloadly.io/faq) explica a renovação de **7 dias** para conta gratuita e a atualização mantendo a mesma conta e identidade do app.

Quando o iOS pedir, confie no desenvolvedor em **Ajustes > Geral > VPN e Gerenciamento de Dispositivo**. Instalações de desenvolvimento podem exigir **Ajustes > Privacidade e Segurança > Modo de Desenvolvedor**, com reinício. Os nomes podem variar com o idioma e a versão do sistema. Não apague o Tocaí para atualizar: importe a versão nova com a mesma conta e bundle ID para preservar seus dados.

## Ligar ao Tocaí do Windows ou Android

1. Conecte os dois aparelhos à mesma rede Wi-Fi. No computador ou Android, abra o Tocaí e ligue o pareamento para mostrar o código.
2. No iPhone/iPad, abra **Aparelhos > Ligar um aparelho**. Permita o acesso à **Rede Local** quando o iOS perguntar. Você pode mudar isso depois em **Ajustes > Privacidade e Segurança > Rede Local > Tocaí**.
3. Escolha o aparelho descoberto ou digite o IP e a porta mostrados nele, por exemplo `192.168.1.10:47800`. Sem porta, o app usa `47800`; o Tocaí pode escolher `47801` a `47805` quando a primeira estiver ocupada.
4. Digite o código de **6 dígitos**. Marque **Usar como fonte de músicas** para trazer a biblioteca. Outros aparelhos podem ficar ligados para ouvir junto e controlar.
5. Abra uma playlist e toque em baixar offline. Você pode acompanhar a fila ali. Ajustes mostra o espaço ocupado e permite limpar os downloads.

HTTP fica restrito a endereços IPv4 privados ou link-local. O app usa a chave de cada aparelho apenas com seu dono e guarda os tokens no Keychain. Ao reencontrar outro IP por UDP, exige a prova HMAC do pareamento antes de atualizar o endereço. A conversa de ouvir junto roda enquanto o app está ativo; o áudio continua com a tela bloqueada. A sincronização é aproximada, sujeita ao atraso de rede e à saída de áudio de cada aparelho.

### Quando a descoberta automática não aparece

A Apple exige o entitlement `com.apple.developer.networking.multicast` para broadcast UDP em **aparelhos físicos**. Uma instalação gratuita comum pode não ter essa autorização. Nesse caso, use o IP manual; ele também serve se o roteador bloquear broadcast. Se o IP mudar e a descoberta não estiver autorizada, atualize o pareamento pelo endereço novo. Redes de convidados ou com isolamento entre clientes podem bloquear a conexão mesmo com o IP correto.
