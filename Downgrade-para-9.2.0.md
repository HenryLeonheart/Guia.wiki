[**Todas** as variações do sysUpdater, _incluindo_ o PlaiSysUpdater, têm uma _pequenissima_ chance de causa um "soft brick" assim que o downgrade estiver completo e a consola reinicie. Isto vai fazer com que o sistema inicie diretamente para o ecrã de erro da Nintendo dizendo aos utilizadores para desligar a consola.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[A razão de isto acontecer é desconhecida mas pode ser evitada ao formatar o sistema antes de fazer downgrade. Acontece com mais frequência a quem tem uma consola de embaixador ou com DSiWare instalado.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Assim que este erro acontece, só pode ser resolvido através da inicialização do modo de segurança (A + R + L + Cima no D-Pad) para atualizar para a versão do sistema mais recente.](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[Neste momento, a versão mais recente é a 11.0.0 que bloqueou completamente todos os meios de fazer downgrade por software e se alguém se deparar com este erro, não vão poder fazer downgrade a não ser que façam um downgrade do firmware](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

---

_Se se deparar com este erro e não conseguir usar o modo de recuperação, pode editar as definições da ligação à internet  desde que a 3DS falhe a ligar-se a qualquer ponto de acesso (como por exemplo o sinal não ter alcance ou desligar o router)_

Esta versão do PlaiSysUpdater (que é compatível com sistemas posteriores ao 9.2.0) usa um exploit instável e por causa disso, pode levar algumas tentativas até aparecerem os botões de escolha.

Se o PlaiSysUpdater deixar de responder em algum ponto durante o downgrade ou deixar de funcionar (que pode acontecer ocasionalmente), deve desligar a 3DS usando o botão de energia. Irá ficar com o que se chama de um "downgrade parcial" ou "parcial" que é recuperável.

Apesar de um sistema que foi downgraded poder mostrar no sistema 9.2.0, poderá não está feito. Deve reiniciar do início e fazer um downgrade uma segunda vez para instalar os ficheiros que estão em falta caso algo falhe a instalar. O Browserhax vai funcionar em downgrades parciais desde que esteja a utilizar a versão recomendada do PlaiSysUpdater.

**TEM de fazer downgrade com o pacote correto para a sua consola/região ou vai brickar.**

**Se estiver na versão 11.0.0, TEM de fazer um downgrade através de um hardmod para completar esta parte com sucesso.**

#### O que é necessário

* O Homebrew Launcher e um ponto de entrada instalado (como o menuhax)
* Versão mais recente do [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Os ficheiros zipados da versão 9.2.0 para a sua consola e região: 
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))  
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full)_n3DS.torrent" target="_blank">New 3DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))    
~
 +    <a href="https://plailect.github.io/Guide/9.2.0-20E(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - EUR</a> ([mirror](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20J(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - JPN</a> ([mirror](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    <a href="https://plailect.github.io/Guide/9.2.0-20U(Full).torrent" target="_blank">Old 3DS or 2DS 9.2.0 - USA</a> ([mirror](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs)) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Instruções

##### Secção I - Trabalho Preparatório

1. Crie uma pasta chmaada `files9` na raíz do cartão SD se ainda não existir
2. Copie a pasta `Decrypt9WIP` do ficheiro zip do Decrypt9WIP para a pasta `/3ds/` do seu cartão SD
3. Copie e substitua a pasta `3ds` do ficheiro zip do PlaiSysUpdater para a raíz do seu cartão SD 
4. Copie a pasta `updates` do pacote do firmware 9.2.0 para a raíz do cartão SD
5. Copie a pasta `updates` do ficheiro zip do firmware 9.2.0 para a raíz do seu cartão SD
6. Reinsira o seu cartão SD na sua 3DS

##### Secção II  - Fazer o Downgrade

1. Inicie o Homebrew Launcher (se seguiu a parte anterior, pode fazê-lo, mantendo pressionado o botão D-Pad para baixo quando inicia a consola)    
2. Abra o PlaiSysUpdater
5. Pressione Y para fazer downgrade para 9.2.0
6. Se estiver preso e não conseguir adquirir o serviço am:u, desligue a 3DS mantendo o botão de energia premido até desligar e tente novamente (isto pode ter de ser repetido algumas vezes)
7. Espere; não toque em nada mesmo que pareça ter bloqueado
8. Se após 30 segundos, ainda estiver preso, é seguro desligar e tentar novamente
9. Se tiver um erro antes da instalação, desligue a 3DS mantendo o botão de energia premido até desligar e tente novamente (isto pode ter de ser repetido algumas vezes)
10. Se tiver um erro a meio da instalação, siga as instruções no inicio para downgrades parciais
11. Se bloquear na linha "Rebooting in 10 seconds" por mais de 10 segundos, pode desligar a 3DS em segurança
13. Navegue até `/Nintendo 3DS/(ID de 32 caracteres)/(ID de 32 caracteres/extdata/` no seu cartão SD
    + Região EUR: Apague `00000098`
    + Região JPN: Apague `00000082`
    + Região USA: Apague `0000008f`
14. Reinsira o cartão SD na 3DS e ligue-a
12. Se ainda tiver um ecrã preto após fazer downgrade e apagado a pasta, [siga este guia de resolução de problemas](Resolucao-de-Problemas#ts_sys_down)
14. Siga as instruções da página [Homebrew Launcher (Browser)](Homebrew-Launcher-(Browser)) (passe à frente a parte de mudar a data e a hora e inicializar os dados no início)

##### Secção III - Iniciar o Decrypt9

1. Verifique nas Definições da Consola, deve estar na versão 9.2.0
2. Inicie o Homebrew Launcher usando o ponto de acesso da sua escolha (como por exemplo o menuhax)
3. Abra o Decrypt9WIP **(Isto pode ter de ser repetido algumas vezes)**
    + Se não conseguir iniciar o Decrypt9WIP depois de várias tentativas, o mais provável que seja é que tenha feito um downgrade parcial e deve refazer a Secção II

Pode continuar a partir da [Parte 2 - ctrtransfer do firmware 2.1.0](Parte-2-(ctrtransfer-do-firmware-2.1.0)).
