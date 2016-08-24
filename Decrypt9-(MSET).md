A primeira coisa que este guia irá fazer é colocar o Decrypt9, que é uma ferramenta multiusos que permite-nos instalar a versão 2.1.0, que contém uma vulnerabilidade que é necessária para hackear o sistema.

Se já tem a sua 3DS hackeada e tem uma configuração com RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções aplicando-as à SysNAND. Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

#### O que é necessário

* Uma Flashcard da DS que funcione na sua versão da 3DS
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/)

#### Instruções

1. Crie uma pasta chmaada `files9` na raíz do cartão SD se ainda não existir
2. Copie o ficheiro `Launcher.dat` e `Decrypt9WIP.dat` do ficheiro zip do Decrypt9WIP para a raíz do cartão SD
3. Reinsira o seu cartão SD na 3DS e pressione Start para reiniciar a sua 3DS
4. Coloque o ficheiro `Decrypt9.nds` do ficheiro zipado Freeway na sua flashcart da DS
5. Inicie a sua flashcart a partir da 3DS
6. Abra o `Decrypt9.nds` usando a sua flashcart
7. Selecione a opção correta para a sua versão do sistema
    + 4.X.X -> "4.x Decrypt9.dat"
    + 6.X.X -> "6.x Decrypt9.dat"
8. Reinicie a consola, depois vá às Definições da Consola, depois "Outras Definições", e depois a "Perfil" e por fim "Perfil Nintendo DS" para iniciar o Decrypt9 (se tiver tudo sido bem feito).

Pode continuar a partir da [Parte 2 - ctrtransfer do firmware 2.1.0](Parte-2-(ctrtransfer-do-firmware-2.1.0)).
