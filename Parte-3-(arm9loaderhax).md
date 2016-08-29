**Não pode usar o OTP de outra consola ou vai bloquear a consola GARANTIDAMENTE.**

O passo final deste guia é instalar o Arm9LoaderHax e configurar o Luma3DS para executar milissegundos após o iniciar da consola. Isto é feito com o SafeA9LHInstaller da [AuroraWright](https://github.com/AuroraWright/).

Isto vai instalar a versão do Arm9LoaderHax da [AuroraWright](https://github.com/AuroraWright/arm9loaderhax)

Também vão ser configurados alguns payloads para usar com o arm9loaderhax, o que nos permite recuperar a consola de algum bloqueio na SysNAND.

#### Visão geral dos passos

Nesta secção, chegamos ao culminar de todo o processo feito até agora: instalar o arm9loaderhax.

Este é quase o melhor exploit no dispositivo que se pode ter porque é instalável permanentemente nas partições FIRM  da NAND e é executado muito antes do sistema operativo iniciar, permitindo não só que funcione em _todas_ as versões instaladas como também proteger e recuperar de quase todas as situações que poderiam causar um bloqueio da consola numa consola sem o a9lh como um menu principal não funcional ou um título não instalado corretamente.

O ficheiro `arm9loaderhax.bin` é o que é executado pelo arm9loaderhax depois de ser carregado pela NAND e pode ser qualquer payload válido arm9. Este ficheiro pode ser substituido a qualquer altura, no entanto o Luma3DS permite a execução de outros payloads através do pressionar de um botão.

Neste caso vai ser usado o Luma3DS da [AuroraWright](https://github.com/AuroraWright/) para abrir a SysNAND modificada diretamente, o que permite dar a volta à necessidade de utilizar uma RedNAND, simplificando o processo de usar uma 3DS hackeada e também poupando espaço no cartão SD.

Assim que o arm9loaderhax esteja instalado e o Luma3DS tenha as opções corretas, restauramos então o backup anterior.

Durante este processo, também vão ser configurados alguns programas como:
* **FBI** _(instala CIAs de jogos e aplicações)_
* **Luma3DS Updater** _(atualiza o CFW facilmente)_
* **Hourglass9** _(permite restaurar as NANDs e outros antes do arranque do SO e permite recuperar de bloqueios da consola como também descarregar cartuchos)_

#### O que é necessário

* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([mirror](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* <a href="https://plailect.github.io/Guide/aeskeydb.torrent" target="_blank">aeskeydb.bin</a> ([mirror](https://mega.nz/#!Y5UEyIJb!_FLHUUqjtfLaez8FNEM3tG7NHWrkkwmyj93ZNUeOUxI)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDTm5VZW1ZcHZ1NzQ))
* Versão mais recente do [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)  
* Versão mais recente do [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Versão mais recente do [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* Versão mais recente do [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Versão mais recente do [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* Versão mais recente do [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases)
* Versão mais recente do [DspDump](https://github.com/Cruel/DspDump/releases)
* Versão mais recente do [FBI](https://github.com/Steveice10/FBI/releases/)
* Versão mais recente do [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip) de Homebrew

#### Instruções

##### Secção I - Trabalho Preparatório

1. **Copie a pasta `/files9/` do seu cartão SD para um local seguro no seu computador e faça backup em vários locais (como por exemplo em sites de armazenamento na nuvem); Eles podem salvá-lo de uma perda total de dados**
1. Create a folder named `cias` on the root of your SD card if it does not already exist
3. Apague a pasta `3ds` da raíz do cartão SD
1. Copie os conteúdos da pasta `starter` do zip do `starter.zip` para a raíz do cartão SD  
2. Tenha a certeza que os ficheiros`NANDmin.bin` e `NANDmin.bin.sha` estão na pasta `/files9/` do seu cartão SD
3. Copie a pasta `a9lh` do `data_input_v2.zip` para a raíz do cartão SD
3. Copie os ficheiros `payload_stage1.bin` e `payload_stage2.bin` do ficheiro zip do arm9loaderhax para a pasta `a9lh` na raíz do cartão SD
2. Copie os ficheiros `arm11.bin` e `arm9.bin` do ficheiro zip do SafeA9LHInstaller zip para a raíz do cartão SD
3. Copie o `hblauncher_loader.cia` do zip do `hblauncher_loader` para a pasta `/cias/` no seu cartão SD
4. Copie o `lumaupdater.cia` do zip do Luma3DS Updater para a pasta `/cias/` no seu cartão SD
2. Copie o `FBI.cia` do zip do FBI para a pasta `/cias/` no seu cartão SD
1. Copie o `arm9loaderhax.bin` e a pasta `luma` do zip do Luma3DS para a raíz do cartão SD
2. Crie uma pasta chamada `luma` na raíz do cartão SD
3. Crie uma pasta chamada `payloads` dentro da pasta `luma` no seu cartão SD
13. Copie o `Hourglass9.bin`do zip do Hourglass9 para a pasta `/luma/payloads/` no seu cartão SD e renomeie o ficheiro `Hourglass9.bin` para `start_Hourglass9.bin`
1. Copie o ficheiro `aeskeydb.bin` para a pasta `/files9/` do seu cartão SD
2. Copie o ficheiro `DspDump.3dsx` para a pasta `/3ds/` do seu cartão SD

##### Section II - Installing arm9loaderhax

12. Reinsira o seu cartão SD na 3DS 2.1.0.
13. Vá a `http://dukesrg.github.io/2xrsa.html?arm11.bin` na sua 3DS.
    + Se encontrar um erro, [siga este guia de resolução de problemas](Troubleshooting#ts_browser)
    + Se o ecrã parecer apresentar problemas, [siga este guia de resolução de problemas](Troubleshooting#ts_safe_a9lh_screen)
14. Pressione (Select) para seguir a Instalação Completa
15. O instalador irá agora colocar o arm9loaderhax no seu dispositivo (tal é bastante rápido)
18. Por agora, encontrar um ecrã preto ou uma mensagem sobre `firmware.bin` no arranque é normal (o Luma3DS não consegue arrancar uma NAND 2.1.0), por isso continue com as instruções
16. Desligue a sua consola, mantenha o botão power premido até se desligar se necessário
18. Copie o ficheiro `OTP.bin` específico da sua consola da pasta `/a9lh/` no seu cartão SD para uma localização segura no seu computador e faça um backup do mesmo para várias localizações (como serviços de armazenamento online) e reinsira então o seu cartão SD na sua 3DS 2.1.0

##### Section III - Configuring Luma3DS

1. Hold select on boot to enter the Luma3DS menu
  + Make sure to start holding the button before pressing power
  + If you get a black screen, [follow this troubleshooting guide](Troubleshooting#ts_sys_a9lh)   
  + If you boot to SafeA9LHInstaller, [follow this troubleshooting guide](Troubleshooting#ts_safe_a9lh)
1. Use the (A) button and the D-Pad to turn on the following:    
 + "Autoboot SysNAND"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. If you are using a New 3DS, you should *also* enable the following:
 + Toggle "New 3DS CPU" to "Clock+L2(x)" for improved game performance
2. Press Start to save and reboot
 + If it freezes, hold the power button until it shuts down, then continue with the instructions
18. For now, booting to a black screen or a message about `firmware.bin` is normal (Luma3DS cannot boot a 2.1.0 NAND), just continue with the instructions

##### Section IV - Restoring the System

**If, before following this guide, you already had an EmuNAND or RedNAND setup and would like to move the contents of your previous EmuNAND or RedNAND to your new SysNAND CFW, now is the time to [follow Move RedNAND](Move-RedNAND).**

1. Open Hourglass9 from arm9loaderhax by holding Start on boot
1. Go to "SysNAND Backup/Restore..."
2. Select "SysNAND Restore"
3. Confirm and restore from `NANDmin.bin`
6. Go to the main menu, then press (Select) to eject your SD card, then put it in your computer
4. Navigate to `/Nintendo 3DS/(32 Character ID)/(32 Character ID)/extdata/00000000/` on your SD card
    + EUR Region: Delete `00000098`
    + JPN Region: Delete `00000082`
    + USA Region: Delete `0000008f`
4. If you started Part 1 with a 3.X or 4.X NAND, copy the following firmware file to `/luma/`
    + New 3DS: [`firmware.bin`](https://mega.nz/#!U91yCaoR!JU1lB8ZqlihyHXcUCwQs95X4-xIzCF8au3RVq8CbKQw) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDdm9wODhtUDRVMjg))
    + Old 3DS: [`firmware.bin`](https://mega.nz/#!5hsSTK6Q!u3o0qQ8BTcnEXj11kHizg3yKXPxH-JXGNBlKi22YrO0) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQU9DOXZFenRqaXc))
6. Reinsert your SD card into your 3DS
4. Your device should now be able to boot properly once more.
  + If you get a black screen, [follow this troubleshooting guide](Troubleshooting#ts_sys_a9lh)
  + If you do not have any usable NAND backups, [follow 9.2.0 ctrtransfer](9.2.0-ctrtransfer) starting on Step 4

##### Secção V - Injetar o FBI

**Se restaurou uma EmuNAND ou RedNAND que já contenha o FBI, pode passar esta secção á frente.**

1. Abra o Hourglass9 a partir do arm9loaderhax ao pressionar o botão Start quando arranca a consola
11. Vá à opção "SysNAND Backup/Restore" e depois escolha a opção "Health&Safety Dump" para descarregar o ficheiro `hs.app` da aplicação de Saúde e Segurança **(Pode usar o botão para Cima / Baixo e Esquerda / Direita para mudar o nome)**
3. Pressione Select para ejetar o cartão SD e colocá-lo no computador
4. Extraia o Universal Inject Generator e copie o ficheiro `hs.app` do cartão SD e o `FBI.cia` do zip do FBI para a pasta `input`
5. Faça duplo clique no ficheiro `go.bat` *(ou execute o ficheiro `go.sh` com o Terminal no Linux, ou faça duplo cliqueno ficheiro `Mac_inject_launcher.app` no Mac)*
6. Copie o ficheiro `FBI_inject_with_banner.app` para a raíz do cartão SD e reinsira o cartão na 3DS
7. Pressione B e depois vá a "SysNAND Backup/Restore" e depois escolha a opção "Health&Safety Inject"
8. Pressione para baixo e selecione `FBI_inject_with_banner.app`, depois pressione A para injetar
9. Vá ao menu principal e pressione Start para reiniciar

##### Section VI - Finalizing setup

6. Update your CFW SysNAND to the latest version using system settings (if it is not already)
    + If you copied a `firmware.bin` to `/luma/` earlier, delete it after updating or you won't be able to boot
8. Open Health and Safety (which is now FBI)
9. Select "SD"
9. Select "cias"
9. Navigate to `FBI.cia` and press (A) to install
9. Navigate to `hblauncher_loader.cia` and press (A) to install
9. Navigate to `lumaupdater.cia` and press (A) to install
10. Exit with the home button
10. Launch the Homebrew Launcher from the home menu
12. Select "DSP Dump"
13. Press (Start) when prompted to exit
14. Reboot while holding Start to launch Hourglass9
15. Go to "SysNAND Backup/Restore", then select "Health&Safety Inject"
16. Select `hs.app` (the original one that doesn't contain FBI), then press (A) and confirm to inject
17. Press (Start) on the main menu to reboot!

Pode usar o Luma3DS Updater para atualizar o Luma3DS para a versão mais atualizada bastando para isso abrir e pressionar o botão A _(isto não é o mesmo que uma atualização do sistema; só descarrega e extrai os novos ficheiros do Luma3DS)_

+ Já não poderá iniciar a consola sem o cartão SD. É normal.
+ Agora irá sempre iniciar a consola na SysNAND com um Firmware Personalizado por defeito.
+ Pode carregar no Select quando liga a consola para iniciar o menu de configuração do Luma3DS.
+ Pode carregar no Start quando liga a consola para iniciar o Hourglass9, uma ferramenta completa da NAND. 

Pode atualizar a sua instalação do arm9loaderhax no futuro seguindo as seguintes instruões na página para [atualizar o arm9loaderhax](https://github.com/HenryLeonheart/Guide_Portuguese/wiki/Atualizar-o-Arm9LoaderHax)

Para utilizar o NTR CFW, descarregue o `ntr.bin` [desta](https://github.com/44670/BootNTR/releases) página e copie o ficheiro para a raíz do cartão SD, depois instale o BootNTR.bin [desta](https://github.com/astronautlevel2/BootNTR/releases/) página.

Mantenha o seu ficheiro `NANDmin.bin`, este pode ser usado para restaurar a sua consola de um bloquio no futuro através do Hourglass9.

Pode remover os backups da NAND da pasta `/files9/` desde que os tenha guardado noutros locais seguros anteriormente.

Pode remover quaisquer ficheiros que estejam no cartão SD que não estejam nesta página.   

![SD Card](https://i.imgur.com/YybGKY3.png)
