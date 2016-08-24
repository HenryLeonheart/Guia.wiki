Esta é uma secção extra para mover os conteúdos de uma RedNAND para a sua nova SysNAND com CFW e depois remover a antiga partição da EmuNAND.

**TEM de já ter completado a Parte 3 e instalado o arm9loaderhax + Luma3DS para usar isto.**

Tenha em atenção que os termos EmuNAND e RedNAND referem-se a maneiras ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

#### O que é necessário

* Uma EmuNAND ou RedNAND existente
* Ter completado a [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax)) até ao início da [Secção IV - Restaurar o Sistema](Parte-3-(arm9loaderhax)#secção-iv---restaurar-o-Sistema)
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)

#### Instruções

1. Copie o `EmuNAND9.bin` do ficheiro zip do EmuNAND9 para a pasta `/luma/payloads/` no seu cartão SD e renomei-o para  `y_EmuNAND9.bin`
2. Reinsira o seu cartão SD na sua 3DS
3. Abra o Hourglass9 a partir do arm9loaderhax, pressionando Start quando liga a consola
4. Vá a "EmuNAND Backup/Restore", e depois selecione a opção "EmuNAND Backup" para fazer backup da sua RedNAND para  `NAND_emu.bin`
5. Pressione B para voltar ao menu principal
6. Vá a "SysNAND Backup/Restore", e depois selecione a opção "SysNAND Restore" para restaurar a sua SysNAND a partir do  `NAND_emu.bin`
7. Pressione Select para ejetar o seu cartão SD
8. Coloque o cartão SD no seu computador, depois copie `NAND_emu.bin` e `NAND_emu.bin.sha` da pasta `/files9/` no seu cartão SD para um local seguro;faça backups em vários locais; este backup vai salvá-lo de um bloqueio da consola se algo correr mal no futuro **(O seu backup deve corresponder a um dos tamanhos [nesta](Tamanho-da-NAND) página; se não corresponder, apague-o e faça um novo!)**
9. Apague o ficheiro `NAND_emu.bin` da pasta `/files9/` no seu cartão SD depois de copiado
10. **Faça backup de todos os ficheiros no seu cartão SD para uma pasta no seu computador, todos os ficheiros irão ser apagados no próximo passo**
11. Reinsira o seu cartão SD na sua 3DS
12. Pressione Start para reiniciar enquanto mantém pressionando o botão Y para abrir o EmuNAND9
13. Vá a  "SD Format Options", e depois "Format SD..."
14. Selecione a opção "Format SD (No EmuNAND)"
15. Pressione Select no menu principal para ejetar o seu cartão SD
16. Coloque o cartão SD no seu computador e copie todos os ficheiros de volta
13. Navegue até `/Nintendo 3DS/(ID de 32 caracteres)/(ID de 32 caracteres)/extdata/` no seu cartão SD
    + Região EUR: Apague `00000098`
    + Região JPN: Apague `00000082`
    + Região USA: Apague `0000008f`
14. Reinsira o seu cartão SD na sua 3DS e inicie a consola
12. Se ainda tiver um ecrã preto após fazer downgrade e apagar a pasta, [siga este guia de resolução de problemas](Resolucao-de-Problemas#ts_sys_down)

Continue a partir da [Parte 3 - arm9loaderhax - Secção V - Injetar o FBI](Parte-3-(arm9loaderhax)#secção-v---Remover-a-rednand-do-seu-cartão-sd)
