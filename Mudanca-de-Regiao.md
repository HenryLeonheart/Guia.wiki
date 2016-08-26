Esta é uma secção complementar do guia para mudar de região numa SysNAND com arm9loaderhax. Isto pode ser feito com a instalação de CIAs para injetar o ficheiro SecureInfo_A da região pretendida.

**É NECESSÁRIO ter completado a parte 3 e instalado o Arm9loaderhax + Luma3DS para fazer isto.**

*Este processo vai desvincular o NNID do seu sistema, dado tornar-se incompatível com ele após a mudança de região. Os NNIDs estão selados numa região da consola que os criou e como tal, não pode ser transferida entre regiões sem ser usado um método [muito complexo e avançado](https://gist.githubusercontent.com/yifanlu/e80db121d38aceb8cca0e03cefd5853b/raw/3c4dd89869156ca0f945a2791e699acfdb32b510/gistfile1.txt).*

ADepois deste processo, apenas as Old 3DS irão poder aceder à eShop depois de criar um NNID. As New 3DS com regiões modificadas não cosneguem aceder à eShop!

**Mudar de região é quase desnecessário dado que o Luma3DS agora permite instalações sem bloqueio regional e [emulação regional por título](https://github.com/AuroraWright/Luma3DS/wiki/Options-and-usage).**


#### O que é necessário

* Versão mais recente do [GodMode9](https://github.com/d0k3/GodMode9/releases/)
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Uma imagem CTR 9.2.0 da sua consola e região
*(se a sua consola não for de uma destas regiões, apenas escolha uma que corresponda à da sua consola)*:
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!lxcWTTCJ!AP8xIzlwdqsGOHRDHpVGhOR-grpPmjFVTTdocpUtt3w)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDYU5OSUg2NS1zajQ))  
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!llUzGZCK!D_e8RfhzUnBFX9sBv-bQXXBJ1ARftMyrLxPCZsCNvrY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDcWF2dFNNeERPTFk))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!1gF1SLTC!Lg8z7FKvdxdc3iOTGX9GWmMX33dQfVGPPklrRNCkTE0)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDalhTaEhDekxlWjg))    
~
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!dt1j1abR!-DXxty0Ca9ERXMM_5WPIu9bOkdy3DP1A96VrIxW0FjQ)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDblQ1ZXNZcXkzLWM))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!4p1xVDyZ!VITvzSRRdUfdsgg_t00LSut9ItAB_mEqxeTqk8NgBPM)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdEQ5NmNUclFsdTQ))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!k8lkjYIR!Bf2CMM4iP1VuNwWaCMnl8WvJFNkX2pQ3H4J_5P_tDDA)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDYW1tbUhtblBBdVU))

#### Instruções

**Algumas consola têm um ficheiro `SecureInfo_B` em vez de `SecureInfo_A`; Isto não causa qualquer problema e deve usar o `SecureInfo_B` nos passos relevantes.**

##### Secção I - Trabalho Preparatório

1. Copie o `GodMode9.bin` da zip do GodMode9 para a pasta `/luma/payloads` no cartão SD e renomeie-o para `up_GodMode9.bin`
2. Copie o `Decrypt9WIP.bin` da zip do Decrypt9WIP para a pasta `/luma/payloads` no cartão SD e renomeie-o para `x_Decrypt9WIP.bin`
3. Copie a imagem ctrtransfer 9.2.0 `.bin` e `.bin.sha` do zip ctrtransfer zip para a pasta `/files9/` no seu cartão SD
4. Reinsira o seu cartão na sua 3DS
4. Abra o Decrypt9 a partir do arm9loaderhax mantendo pressionado o botão X durante o arranque da consola
1. Vá a "SysNAND Options" e depois "CTRNAND Transfer", por fim, "Auto CTRNAND Transfer"
2. Selecione a imgem ctrtransfer do firmware 9.2.0 quando pedido, pressionando A
2. **Faça backup da SysNAND para `NANDmin.bin` quando pedido, pressionando o botão A**
3. Permita que o processo de transferência procedo automaticamente. isto pode demorar algum tempo
2. Assim que a transferência esteja completa, pressione Select para ejetar o seu cartão SD
3. Coloque o seu cartão SD no computador e copie `NANDmin.bin` e `NANDmin.bin.sha` da pasta `/files9/` do seu cartão SD para um local seguro; faça backups em vários locais; este backup vai salvá-lo de um bloqueio da consola se algo correr mal no futuro **(O seu backup deve corresponder a um dos tamanhos [nesta](Tamanho-da-NAND) página; se não corresponder, apague-o e faça um novo!)**
4. Apague a imagem ctrtransfer do firmware 9.2.0 da pasta `/files9/` do seu cartão D depois de copiada
5. Reinsira o seu cartão na sua 3DS

##### Secção II - Editar o SecureInfo

13. Inicie o GodMode9 através do arm9loaderhax pressionando o botão para Cima
**(Tenha MUITO cuidado com esta ferramenta, ela pode bloquear a sua consola se a manusear incorretamente, mesmo com o arm9loaderhax instalado!)**
14. Navegue para `SYSNAND CTRNAND` -> `data` -> (ID de 32 caracteres) -> `sysdata` -> `00010038`
15. Mantenha pressionado o botão R e depois pressione X no `00000000` para renomear este ficheiro
16. Pressione o botão para Cima para mudar o nome para `10000000`
17. Pressione A para guardar as mudanças
18. Pressione A para desbloquear a escrita na SysNAND e depois pressione a combinação de teclas dada
19. Navegue até ao menu principal
20. Navegue até `SYSNAND CTRNAND` -> `rw` -> `sys`
15. Pressione Y no ficheiro `SecureInfo_A` para copiá-lo
16. Pressione Y para colar uma cópia do `SecureInfo_A`
17. Selecione "Copy path(s)"
19. Selecione "Choose new name"
20. Use o D-Pad para renomear o ficheiro  para `SecureInfo_C`, pressionando A quando estiver pronto (substitua qualquer `SecureInfo_C` existente)
21. Faça scroll até o `SecureInfo_C` que acabou de colar
22. Pressione A no `SecureInfo_C` e selecione "Show in Hexeditor"
23. Pressione A para continuar
24. Pressione A para entrar no modo de edição
25. Vá ao início da linha 00000100 e pressione A
26. Mantenha carregado o botão A enquanto pressiona para Cima ou para Baixo no D-Pad para editar o número
27. Vá ao inicio da linha 00000100 e mude o primeiro par de números para um dos seguintes pares que correspondem à *região que pretende mudar*:
    - "00" : JPN
    - "01" : USA
    - "02" : EUR
28. Pressione B para sair do modo de edição e pressione B novamente para voltar ao diretório
29. Deve ver um `SecureInfo_A` e um `SecureInfo_C` se tudo tiver sido feito corretamente (`SecureInfo_C` é usado em vez do `SecureInfo_A` quando usa o Luma3DS se detetar o ficheiro quando a consola inicia)
30. Pressione Start para reiniciar

Pode atualizar a sua consola agora para a versão mais recente no seu CFW SysNAND
