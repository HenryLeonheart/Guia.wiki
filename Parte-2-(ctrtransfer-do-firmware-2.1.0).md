**Se atualizar uma New 3DS com o firmware 2.1.0 através do sistema nas Definições da Consola, VAI bloquear a consola. Siga os passos como estão escritos!**

Se fez um downgrade para 2.1.0 na *New 3DS** ou **2DS** e **deixou o switch de Comunicação Wireless desligado**, pode ligá-lo outra vez removendo a bateria durante vários segundos e depois voltar a ligar a consola.

___

#### Descrição dos passos

O OTP é uma região única que gera as chaves especificas da consola mas ainda não se sabe como.

O OTP é um requisito para usar o arm9laoderhax, que lhe permite, entre várias coisas, um arranque 100% das vezes perfeito, acesso rápido ao kernel ARM9 que permite desbloquear a consola sem um hardmod e usar outras ferramentas fantásticas.

Desde a versão 3.0.0 que o OTP foi selado no arranque da SysNAND. Existe uma vulnerabilidade para a New 3DS que funciona na versão 9.6 mas requer hardware extra. A solução que está a ser usada é flashar uma partição[CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) da versão 2.1.0 do firmware na consola, o que nos permite recuperar o OTP.

Mais informações [aqui](Informacoes-sobre-o-OTP) e [aqui](https://3dbrew.org/wiki/OTP_Registers).

Nesta secção iremos flashar a partição [CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) da versão 2.1.0 do firmware para tirar partido de um lapso da Nintendo na versão 2.1.0 com o propósito de extrair o [OTP](Informacoes-sobre-o-OTP) único da sua consola. Este ficheiro OTP é necessário para instalar o arm9loaderhax e **NÃO** pode ser usada em outras consolas.

Isto é feito através de instalar uma [imagem ctrtansfer](https://www.reddit.com/r/3dshacks/comments/4zhe4a/)pré-feita que contém o firmware 2.1.0, copiar os ficheiros específicos da sua consola (como os ficheiros `moveable.sed` e `SecureInfo_A`) para lá e reparar a base de dados de títulos. Na New 3DS, a slot de encriptação da CTRNAND é também trocada e instala um cabeçalho NCSD para a NAND, que permite que inicie o firmware 2.1.0 que é exclusivo da Old 3DS.

#### O que é necessário

* Vai ter de ter iniciado o Decrypt9 através de um dos pontos de acesso indicados na [Parte 1 - Decrypt9](Parte-1-(Decrypt9)) entrypoints
* Uma imagem ctrtransfer do firmware 2.1.0 da sua consola e região 
*(se a sua consola não for de uma destas regiões, apenas escolha uma que corresponda à da sua consola)*:
  +    <a href="https://plailect.github.io/Guide/2.1.0-4E_ctrtransfer_o3ds.torrent" target="_blank">New 3DS or Old 3DS or 2DS 2.1.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!Z8tRWayJ!10NZ5XMLSnxZGbCoWJV_gpIFijGqoTGVypxZhnD5jwI)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDTXA2NnhJam5rek0))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4J_ctrtransfer_o3ds.torrent" target="_blank">New 3DS or Old 3DS or 2DS 2.1.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!Qg8hDI4A!UYWnbirgP8s1rOHhNvYRxNeg1o2GiWQwXqDlZU5ujEo)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDMW45Z3dSZE1EazQ))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4U_ctrtransfer_o3ds.torrent" target="_blank">New 3DS or Old 3DS or 2DS 2.1.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!V1ETXBbQ!FkHKgyYChauQmkwLb3Y8QpjHKbDJBl8sxj_EtGjEEos)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQ3dNdFRYTE53RnM))

#### Instruções

Deve ter o Decrypt9 para estes passos. Se não tem o Decrypt9, siga a [Parte 1 - Decrypt9](Parte-1-(Decrypt9))

1. Copie o `.bin` e `.bin.sha` da versão 2.1.0 do zip do ctrtransfer para a pasta `/files9/` no seu cartão SD
2. Reinsira o seu cartão SD na 3DS
3. Vá a "SysNAND Options", depois "CTRNAND Transfer" e por fim "Auto CTRNAND Transfer"
4. Selecione a imagem ctrtransfer 2.1.0 quando pedido, pressionando A
5. **Faça backup da SysNAND para **`NANDmin.bin`** quando pedido, pressionando A**
     + Se não tem espaço suficiente e isto é ignorado, pode continuar com as instruções; A Parte 3 tem em conta esta possibilidade
6. Permita que o processo de transferência procedo automaticamente. isto pode demorar algum tempo
7. Assim que a transferência esteja completa, pressione Select para ejetar o seu cartão SD
8. Apague a imagem ctrtransfer do firmware 2.1.0 da pasta `/files9/` do seu cartão SD depois de copiada
9. Deixe o cartão SD fora da sua 3DS
10. Pressione Start para reiniciar a consola sem o cartão SD inserido
    + Pode inserir o cartão SD na versão 2.1 depois de a consola ter entrado no menu principal, mas não vai completar o processo de arranque completo se o inserir antes

*(Distorções ou perda de cor do ecrã são normais para alguns dispositivos enquanto na versão 2.1.0, estes desaparecem depois de restaurar o seu backup.)*

**Colocar uma New 3DS que esteja no firmware 2.1.0 no modo de suspensão causa bloqueios IRRECUPERÁVEIS Deve evitar ao máximo fechar a sua consola e ir diretamente para a [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax)) para prevenir isso!**

Pode continuar agora com a [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax)).
