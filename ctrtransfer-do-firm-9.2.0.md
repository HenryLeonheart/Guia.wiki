Se começou na versão **na Old 3DS**, este guia é para si.

Se fez downgrade para 2.1.0 numa **Old 3DS, 2DS ou New 3DS** mas por algum motivo **não tem um backup da NAND funcional**, este guia é para si.

Se já tem a sua 3DS hackeada e tem uma configuração com RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções aplicando-as à SysNAND. Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

#### O que é necessário

* Tudo da secção "O que é necessário" da [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax))
* Imagem ctrtransfer do firm 9.2.0 da sua consola e região
*(se a sua consola não for de uma destas regiões, apenas escolha uma que corresponda à da sua consola)*:
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!lxcWTTCJ!AP8xIzlwdqsGOHRDHpVGhOR-grpPmjFVTTdocpUtt3w)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDYU5OSUg2NS1zajQ))  
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!llUzGZCK!D_e8RfhzUnBFX9sBv-bQXXBJ1ARftMyrLxPCZsCNvrY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDcWF2dFNNeERPTFk))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_n3DS.torrent" target="_blank">New 3DS 9.2.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!1gF1SLTC!Lg8z7FKvdxdc3iOTGX9GWmMX33dQfVGPPklrRNCkTE0)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDalhTaEhDekxlWjg))    
~
  +    <a href="https://plailect.github.io/Guide/9.2.0-20E_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!dt1j1abR!-DXxty0Ca9ERXMM_5WPIu9bOkdy3DP1A96VrIxW0FjQ)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDblQ1ZXNZcXkzLWM))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20J_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!4p1xVDyZ!VITvzSRRdUfdsgg_t00LSut9ItAB_mEqxeTqk8NgBPM)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDdEQ5NmNUclFsdTQ))    
  +    <a href="https://plailect.github.io/Guide/9.2.0-20U_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 9.2.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!k8lkjYIR!Bf2CMM4iP1VuNwWaCMnl8WvJFNkX2pQ3H4J_5P_tDDA)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDYW1tbUhtblBBdVU))

#### Instruções

1. Faça a  [Parte 3 - arm9loaderhax - Secção I - Trabalho Preparatório](Parte-3-(arm9loaderhax)#Secção-i---Trabalho-Preparatório)
2. Faça a [Parte 3 - arm9loaderhax - Secção II - Instalar o arm9loaderhax](Parte-3-(arm9loaderhax)#Secção-ii---Instalar-o-arm9loaderhax)
3. Faça a [Parte 3 - arm9loaderhax - Secção III - Configurar o Luma3DS](Parte-3-(arm9loaderhax)#Secção-iii---Configurar-o-Luma3DS)
4. Copie a imagem ctrtransfer 9.2.0 `.bin` e `.bin.sha` do zip ctrtransfer zip para a pasta `/files9/` no seu cartão SD
5. Copie os ficheiro`Decrypt9WIP.bin` para a pasta `/luma/payloads/` no seu cartão SD e renomei o ficheiro para `x_Decrypt9WIP.bin`
6. Reinsira o seu cartão na sua 3DS
7. Abra o Decrypt9 a partir do arm9loaderhax mantendo pressionado o botão X durante o arranque da consola
8. Vá a "SysNAND Options" e depois "CTRNAND Transfer", por fim, "Auto CTRNAND Transfer"
9. Selecione a imgem ctrtransfer do firmware 9.2.0 quando pedido, pressionando A
10. **Faça backup da SysNAND para `NANDmin.bin` quando pedido, pressionando o botão A**
11. Permita que o processo de transferência procedo automaticamente. isto pode demorar algum tempo
12. Assim que a transferência esteja completa, pressione Select para ejetar o seu cartão SD
13. Coloque o seu cartão SD no computador e copie `NANDmin.bin` e `NANDmin.bin.sha` da pasta `/files9/` do seu cartão SD para um local seguro; faça backups em vários locais; este backup vai salvá-lo de um bloqueio da consola se algo correr mal no futuro **(O seu backup deve corresponder a um dos tamanhos [nesta](Tamanho-da-NAND) página; se não corresponder, apague-o e faça um novo!)**
14. Apague a imagem ctrtransfer do firmware 9.2.0 da pasta `/files9/` do seu cartão D depois de copiada
15. Reinsira o seu cartão na sua 3DS
16. Pressione Start para reiniciar
17. Faça a [Parte 3 - arm9loaderhax - Secção V - Injetar o FBI](Parte-3-(arm9loaderhax)#secção-v---Remover-a-rednand-do-seu-cartão-sd)
18. Faça a [Parte 3 - arm9loaderhax - Secção VI - Terminar a configuração](Parte-3-(arm9loaderhax)#secção-vi---Terminar-a-configuração)
19. Leia o resto da [Part 3 - arm9loaderhax](Parte-3-(arm9loaderhax))
