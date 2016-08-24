A primeira coisa que este guia irá fazer é colocar o Decrypt9, que é uma ferramenta multiusos que permite-nos instalar a versão 2.1.0, que contém uma vulnerabilidade que é necessária para hackear o sistema.

Se já tem a sua 3DS hackeada e tem uma configuração com RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções aplicando-as à SysNAND. Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

#### O que é necessário

* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)

#### Instruções

1. Crie uma pasta chmaada `files9` na raíz do cartão SD se ainda não existir
2. Copie o ficheiro `Launcher.dat` e `Decrypt9WIP.dat` do ficheiro zip do Decrypt9WIP para a raíz do cartão SD
3. Reinsira o seu cartão SD na 3DS e pressione Start para reiniciar a sua 3DS
4. Abra o browser e vá a um dos seguintes URLs na sua 3DS
    + `https://dukesrg.github.io/?Decrypt9WIP.dat`
    + `http://go.gateway-3ds.com/`
    + `http://www.reboot.ms/3ds/load.html?Launcher.dat`
    + `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`
    + Se tiver um erro, [siga este guia de resolução de problemas](Resolucao-de-Problemas#ts_browser)
5. Se o exploit tiver sido bem sucedido, o Decrypt9 terá sido iniciado

Pode continuar a partir da [Parte 2 - ctrtransfer do firmware 2.1.0](Parte-2-(ctrtransfer-do-firmware-2.1.0)).