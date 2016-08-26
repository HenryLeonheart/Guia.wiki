Se não consegue ligar a 3DS, por favor veja a secção relevante ao seu problema e siga as instruções apresentadas. Se a solução apresentada funcionar, continue a seguir o guia principal.

(Esta secção é um pouco extensa, tente usar o atalho Ctrl+F e procure pelo seu problema.)

**Se mesmo assim não consegue resolver o seu problema e precisa de alguém que o ajude, por favor faça upload de todos os ficheiros .log da raíz do seu cartão SD para um [Gist](https://gist.github.com/) e peça ajuda com toda a informação detalhada que possuir acerca do seu problema e o que tentou.**

## <a name="ts_browser" />Um exploit baseado no browser não está a funcionar
Os exploits baseados no browser (como o browserhax ou 2xrsa) são muitas vezes instáveis e causam "crashes" frequentementem mas muitas vezes podem ser resolvidos se seguir os seguintes passos.

1. Abra o browser e depois as definições do browser
   1. Faça scroll até ao final e carregue no botão para apagar todos os dados
   2. Tente o exploit de novo

## <a name="ts_safe_a9lh" />O Sistema inicia diretamente para o SafeA9LHInstaller

Copiou o ficheiro `arm9loaderhax.bin` errado para o seu cartão SD (só era suposto copiar a pasta `3ds` e o ficheiro `SafeA9LHInstaller.dat` do zip do SafeA9LHInstaller).

1. Use o ficheiro `arm9loaderhax.bin`correto
   1. Copie o ficheiro `arm9loaderhax.bin` do ficheiro zipado do Luma3DS para a raíz do cartão SD
   2. Reinicie e pressione Select para continuar

## <a name="ts_safe_a9lh_screen" />O SafeA9LHInstaller mostra um ecrã distorcido/com erros
Isto pode aconteer ocasionalmente, mas a razão é desconhecida. Os botões irão funcionar na mesma mas o ecrã irá ter um aspeto distorcido.

1. Siga as instruções normalmente
   1. Pressione Select e o arm9loaderhax irá ser instalado
   2. A consola irá reiniciar

## <a name="ts_dsiware" />Depois de fazer o downgrade via DSiWare, o meu save hackeado desapareceu

1. Se não tem o jogo, vincule o NNID onde comprou o jogo na **3DS #2** e irá poder descarregar o jogo na **3DS #2**
1. Na **3DS #1**, siga [Downgrade via DSiWare - Secção III - Instalar o save](Downgrade-via-DSiWare#secção-iii---instalar-o-save)
3. Na **3DS #1**, vá às Definições da Consola, "Gestão de dados", "DSiWare", e copie o jogo DSiWare para o seu cartão SD
4. Ou coloque o cartão SD da **3DS #1** na **3DS #2**, ou renomeie a pasta `Nintendo 3DS` no cartão SD da **3DS #2** e copie a pasta `Nintendo 3DS` do cartão SD da **3DS #1** para o cartão SD da **3DS #2**
4. Na **3DS #2**, vá às Definições da Consola, "Gestão de dados", "DSiWare", e copie o jogo DSiWare para o seu cartão SD
5. Coloque os cartões SD como estavam e continue com o Downgrade.

## <a name="ts_otp_helper" />O Decrypt9 ou o Hourglass9 não restaura / não encontra um backup da minha NAND

1. Tenha a certeza que não tem uma pasta chamada "Decrypt9" **na raíz** do cartão SD
2. Tente voltar a descarregar e voltar a copiar os ficheiros do OTPHelper
3. Tente verificar que o sistema de ficheiros do cartão SD com algo `fsck.vfat <Caminho da partição do SD>` (no *nix) ou `CHKDSK <Letra do SD> /F` (no Windows)
4. Tente fazer backup dos ficheiros SD, voltar a formatar e copiar novamente
5. Tente um outro cartão SD

## <a name="ts_sys_down" />Ecrã preto na SysNAND após fazer downgrade

1. Tente ligar  3DS sem o cartão SD e depois reinseri-lo após a consola ligar.
   1. Desligue a consola carregando no botão de energia.
   2. Retire o cartão SD.
   3. Ligue a 3DS.
   4. Quando o menu inicial aparecer, reinsira o cartão SD.
2. Se tiver um hardmod ou um backup da NAND, faça flash de um backup novamente na sysNAND.
3. Tente iniciar o modo de recuperação e atualizar o sistema.
   *Isto provavelmente não vai funcionar com uma Old 3DS que teve um downgrade para 2.1.0*    
   **Isto VAI bloquear uma New 3DS que teve um downgrade para 2.1.0**
   1. Desligue a consola carregando no botão de energia.
   2. Carregue no L+R+A+Up.
   3. Ligue a 3DS.
   4. Se entrar no modo seguro, atualize a 3DS *apenas se tiver um ponto de entrada para a versão mais recente do firmware e que seja possível downgrade nessa versão* e tente fazer downgrade novamente.
4. A sua 3DS pode estar bloqueada. Para suporte, peça ajuda no [#3dshacks no IRC Rizon](https://gate.omicron.pw/)

## <a name="ts_sys_a9lh" />Ecrã preto na SysNAND quando inicia após instalar o Arm9LoaderHax

1. Verifique que tem um payload funcional.
   1. Verifique se existe um `arm9loaderhax.bin` na raíz do cartão SD.
2. Tente fazer reset à configuração do Luma e corrija as opções.
   1. Apague o `/luma/config.bin` do seu cartão SD
   2. Coloque as suas opções e veja se inicia
3. Tente abrir o Hourglass9
   1. Carregue no Start quando ligar a consola
4. Tente apagar a extdata do seu menu principal
   1. Navegue até `/Nintendo 3DS/(ID de 32 caracteres)/(ID de 32 caracteres)/extdata/` no seu cartão SD
       + Região EUR: Apague `00000098`
       + Região JPN: Apague `00000082`
       + Região USA: Apague `0000008f`
5. Se **NÃO** começou na Parte 1 com uma NAND 3.X ou 4.X, tenha a certeza que não tem um ficheiro `firmware.bin` na pasta  `/luma/`
6. Se começou com a Parte 1 com uma NAND 3.X ou 4.X, tenha a certeza que copiou o ficheiro `firmware.bin` para a pasta  `/luma/`
    + New 3DS: [`firmware.bin`](https://mega.nz/#!U91yCaoR!JU1lB8ZqlihyHXcUCwQs95X4-xIzCF8au3RVq8CbKQw) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDdm9wODhtUDRVMjg))
    + Old 3DS: [`firmware.bin`](https://mega.nz/#!5hsSTK6Q!u3o0qQ8BTcnEXj11kHizg3yKXPxH-JXGNBlKi22YrO0) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQU9DOXZFenRqaXc))
7. Tente [este](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing))payload de teste.
   1. Renomeie `/arm9loaderhax.bin`, se existir para outra coisa.
   2. Coloque o `arm9loaderhax.bin` do arquivo acima na raíz do cartão SD.
   3. Insira o cartão SD na 3DS e ligue-a.
   4. Pressione A. A sua 3DS deve desligar; Isto significa que o Arm9LoaderHax está a funcionar e outra coisa é que não está funcional; A sua consola **não** está bloqueada.
8. Se fez um downgrade préviamente com um Gateway, leia [isto](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-a-black-screen-on-boot-with-an-old-3ds-which-has-been-downgraded-from-the-gateway-menu-in-the-past)
9. A sua 3DS pode estar brickada. Para suporte, peça ajuda no [#3dshacks no IRC Rizon](https://gate.omicron.pw/)

## <a name="ts_sys_blue" />Ecrã azul quando a 3DS liga (erro de bootrom)

1. A sua 3DS está bloqueada.
2. Vai precisar de um [hardmod](https://gbatemp.net/threads/414498/) ou reparação / substituição da sua consola.
