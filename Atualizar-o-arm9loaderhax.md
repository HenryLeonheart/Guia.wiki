A instalação atual do arm9loaderhax consiste na instalação de payloads dentro da partição do firmware no chip da NAND, que é soldado na própria placa-mãe. Estes payloads são atualizados raramente e serve somente para iniciar o `arm9loaderhax.bin` do cartão SD, que neste caso é o Luma3DS.

Até agora, o arm9loaderhax só foi atualizado uma vez.

A versão antiga do arm9loaderhax (às vezes apelidada "v1" porque foi instalada com o SafeA9LHInstaller v1) era a versão mais recente da [implementação inicial do Delebile](https://github.com/delebile/arm9loaderhax).

A nova versão do arm9loaderhax (às vezes apelidada "v2" porque é instalada usando o SafeA9LHInstaller v2 ou FIRM81 devido ao uso dos ficheiros do firmware 8.1 para haver mais espaço para payloads maiores) é a versão mais recente da versão do arm9loaderhax da [AuroraWright](https://github.com/AuroraWright/arm9loaderhax) vinda da [implementação inicial do Delebile](https://github.com/delebile/arm9loaderhax).

Estes passos também vão atualizar os vários payloads e a base de dados de chaves AES

#### O que é necessário

* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([mirror](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* Versão mais recente do [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* Versão mais recente do [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Versão mais recente do [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* Versão mais recente do [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Versão mais recente do [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)

#### Instruções

**Para todas estas instruções, SUBSTITUA quaisquer ficheiros existentes no seu cartão SD**

1. Apague qualquer ficheiro `aeskeydb.bin` existente da raíz do seu cartão SD
2. Copie o ficheiro `aeskeydb.bin` para a pasta `/files9/` do seu cartão SD
3. Copie o ficheiro `Hourglass9.bin` do zip do Hourglass9 para a pasta `/luma/payloads/` que se encontra no seu cartão SD e renomeio o ficheiro para `start_Hourglass9.bin`
4. Copie o ficheiro `EmuNAND9.bin` do zip do EmuNAND9 para a pasta `/luma/payloads/` que se encontra no seu cartão SD e renomeio o ficheiro para `y_EmuNAND9.bin`
5. Copie o ficheiro `Decrypt9WIP.bin` do zip do Decrypt9WIP para a pasta `/luma/payloads/` que se encontra no seu cartão SD e renomeio o ficheiro para `x_Decrypt9WIP.bin`
6. Copie o ficheiro `arm9loaderhax.bin` do zip do SafeA9LHInstaller para a pasta `/luma/payloads/` que se encontra no seu cartão SD e renomeio o ficheiro para `down_safea9lhinstaller.bin`
7. Copie a pasta `a9lh` do ficheiro zip `data_input_v2.zip` para a raíz do seu cartão SD
8. Copie os ficheiros `payload_stage1.bin` e `payload_stage2.bin` do ficheiro zip do arm9loaderhax zip para a pasta `a9lh` no seu cartão SD
9. Reinsira o cartão SD na sua 3DS
10. Inicie a consola enquanto pressiona o botão para baixo do D-Pad
11. Pressione Select para atualizar o arm9loaderhax
12. Desligue a consola e coloque o cartão SD no seu computador
13. Apague a pasta `a9lh` da raíz do seu cartão SD
14. Apague o ficheiro `down_safea9lhinstaller.bin` da pasta `/luma/payloads`
15. Reinsira o cartão SD na sua 3DS e inicie a consola
