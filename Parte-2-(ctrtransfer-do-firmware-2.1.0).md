**Se atualizar uma New 3DS com o firmware 2.1.0 através do sistema nas Definições da Consola, VAI bloquear a consola. Siga os passos como estão escritos!**

Se fez um downgrade para 2.1.0 na *New 3DS** ou **2DS** e **deixou o switch de Comunicação Wireless desligado**, pode ligá-lo outra vez removendo a bateria durante vários segundos e depois voltar a ligar a consola.

___

#### Descrição dos passos

The OTP is a console unique region from which console specific keys seem to be derived, although it is unknown how.

The OTP is a requirement to use arm9loaderhax, which gets you, among other things, 100% boot rate and very early ARM9 kernel access allowing you to unbrick yourself without a hardmod and use other awesome tools.

Since version 3.0, the OTP is locked out early in sysNAND boot. There is a New 3DS only exploit that works on 9.6, but it requires extra hardware. The solution we are using is to flash a 2.1.0 [CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) partition and firmware to the device, allowing us to retrieve the OTP.

Mais informações [aqui](Informacoes-sobre-o-OTP) e [aqui](https://3dbrew.org/wiki/OTP_Registers).

In this section, we will be flashing your console's [CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) partition to 2.1.0 in order to take advantage of an oversight in 2.1.0 for the purpose of extracting the [OTP](OTP-Info) unique to your console. This OTP file is required to install arm9loaderhax, and **cannot** be shared with other consoles.

This is accomplished by installing a premade ctrtransfer image containing 2.1.0, copying your console specific files (such as `moveable.sed` and `SecureInfo_A`) to it, then fixing the title databases. On New 3DS, it also swaps CTRNAND's encryption slot and installs an Old 3DS NCSD header to NAND, allowing it to boot the Old 3DS only 2.1.0 firmware.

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
1. Vá a "SysNAND Options", depois "CTRNAND Transfer" e por fim "Auto CTRNAND Transfer"
2. Selecione a imagem ctrtransfer 2.1.0 quando pedido, pressionando A
2. **Faça backup da SysNAND para `NANDmin.bin` quando pedido, pressionando A**
3. Permita que o processo de transferência procedo automaticamente. isto pode demorar algum tempo
2. Assim que a transferência esteja completa, pressione Select para ejetar o seu cartão SD
4. Apague a imagem ctrtransfer do firmware 2.1.0 da pasta /files9/ do seu cartão SD depois de copiada
5. Deixe o cartão SD fora da sua 3DS
6. Pressione Start para reiniciar a consola sem o cartão SD inserido
    + Pode inserir o cartão SD na versão 2.1 depois de a consola ter entrado no menu principal, mas não vai completar o processo de arranque completo se o inserir antes

*(Distorções ou perda de cor do ecrã são normais para alguns dispositivos enquanto na versão 2.1.0, estes desaparecem depois de restaurar o seu backup.)*

**Colocar uma New 3DS que esteja no firmware 2.1.0 no modo de suspensão causa bloqueios IRRECUPERÁVEIS Deve evitar ao máximo fechar a sua consola e ir diretamente para a [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax)) para prevenir isso!**

Pode continuar agora com a [Parte 3 - arm9loaderhax](Parte-3-(arm9loaderhax)).
