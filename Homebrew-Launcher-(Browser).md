O Homebrew Launcher tem vários pontos de entrada diferentes, ou métodos de arranque. O mais comum é o browserhax, que arranca o Homebrew Launcher utilizando apenas o navegador incluído. Este pode então ser usado para instalar o menuhax, que permite carregar num botão enquanto a consola arranca para executar o Homebrew Launcher antes de iniciar o resto do sistema.

**9.0.0 - 9.8.0**: Passe à frente a parte de mudar a data e hora e inicilizar os dados no início.

**9.9.0 a 10.7.0**: Deve seguir este guia tal como se encontra.

**11.0.0: TEM de já ter feito um [downgrade do firmware](Downgrade-do-Firmware).**
 
Se está a usar um jogo para hax porque a sua versão do browser é incompatível, vai precisar de entrar no Homebrew Launcher usando-o e instalar o menuhax. Depois de instalar o menuhax, já não necessita do jogo para completar o resto do guia.

#### O que é necessário

+ O [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) de Homebrew
+ Uma ligação à Internet configurada na 3DS

#### Instruções

1. Copie os conteúdos da pasta `starter` em `starter.zip` para a raíz do cartão SD.
2. Abra o menu de temas, altere o tema para um diferente e depois altere para o original. Isto é necessário para inicializar os dados de temas.
3. Abra a aplicação Definições da Consola, depois vá a "Outras Definições" e carregue em "Data e Hora"
4. Altere a data para `1 de Janeiro de 2000`
5. Altere a hora para  `00:00`
6. Inicie o navegador web e depois abra as definições do navegador o mais depressa possível
7. Desça para baixo e carregue em "Apagar os Dados Guardados" o mais rápido possível
8. Navegue para `http://yls8.mtheall.com/3dsbrowserhax_auto.php` na sua 3DS ou scaneie o código QR abaixo (se aparecer um barra de deslocamento, faça zoom até ao máximo e toque no extremo direito do mesmo; tal pode requerer algumas tentativas)
![browserhax_auto](https://yls8.mtheall.com/3dsbrowserhax_auto_qrcode.png)
    + Se tiver uma barra de deslocamento, faça zoom até ela e carregue na ponta direita dela; pode ter de repetir algumas vezes
    + Se tiver algum erro, siga [este guia de resolução de problemas](Resolucao-de-Problemas#ts_browser)
9. A sua consola deverá abrir o homebrew menu
10. Abra a aplicação menuhax_manager v3.0
11. Carregue no botão A para selecionar a opção "Install", depois pressione B e enquanto instala, tenha atenção que pode apresentar alguns erros, mas não há problema desde que apresente “Install finished successfully.” no fim
12. Volte ao menu menuhax_manager e selecione "Configure menuhax"
13. Carregue no botão A para continuar e selecione "Type1"
14. Carregue no botão inferior do D-Pad e depois toque no ecrã tátil; este é o botão recomendado para iniciar o menuhax neste guia porque não interfere com quaisquer outras funções de ferramentas que vamos utilizar
15. Regresse ao menu principal do menuhax_manager, pressione B seguido de Start para voltar ao Homebrew Launcher
16. Utilize o botão Start para reiniciar

Pode agora carregar no botão inferior do D-Pad enquanto o Sistema arranca para iniciar o menu do Homebrew Launcher

### Todas as versões acima de 9.2.0 devem continuar para a página [Downgrade para 9.2.0](Downgrade-para-9.2.0).

___

### Se está numa versão entre 9.0.0 e 9.2.0, faça o seguinte:

#### O que é necessário

* The Homebrew Launcher and an installed entrypoint (such as menuhax)
* The latest release of [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)

#### Instruções

1. Crie uma pasta chmaada `files9` na raíz do cartão SD se ainda não existir
2. Copie a pasta `Decrypt9WIP` do ficheiro zip do Decrypt9WIP para a pasta `/3ds/` do seu cartão SD
3. Reinsira o seu cartão SD na 3DS e pressione Start para reiniciar a sua 3DS
1. Verifique nas Definições da Consola, deve estar na versão 9.2.0
2. Inicie o Homebrew Launcher usando o ponto de acesso da sua escolha (como por exemplo o menuhax)
3. Abra o Decrypt9WIP **(Isto pode ter de ser repetido algumas vezes)**
    + Se não conseguir iniciar o Decrypt9WIP depois de várias tentativas, o mais provável que seja é que tenha feito um downgrade parcial e deve refazer a Secção II

Pode continuar a partir da [Parte 2 - ctrtransfer do firmware 2.1.0](Parte-2-(ctrtransfer-do-firmware-2.1.0)).

