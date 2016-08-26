A primeira coisa que este guia irá fazer é colocar o Decrypt9, que é uma ferramenta multiusos que permite-nos instalar a versão 2.1.0, que contém uma vulnerabilidade que é necessária para hackear o sistema.

Se já tem a sua 3DS hackeada e tem uma configuração com RedNAND, este guia lida exclusivamente com a SysNAND e deve seguir todas as instruções aplicando-as à SysNAND. Tome nota que os termos EmuNAND e RedNAND referem-se a métodos ligeiramente diferentes do [mesmo conceito](http://3dbrew.org/wiki/NAND_Redirection).

As duas colunas na tabela referem-se ao último número da sua versão (que corresponde à versão do browser instalado no sistema). Se a versão for -0, então não tem um borwser, enquanto que qualquer número acima de -0 indica que tem um browser instalado.

**Os campos "De" e "Para" são inclusivos. Isto quer dizer que por exemplo, a fila "de 9.0.0 para 9.2.0" incluí as versões 9.0.0, 9.1.0 e 9.2.0.**
 
No caso da versão "5.0.0-0U" por exemplo, deve seguir a coluna "Sem Browser" column e a fila 5.0.0 para 5.1.0 porque o sistema está numa versão em que aquele intervalo não tem browser instalado.

##### Para todas as versões, pode fazer uma [Atualização por cartucho](Atualizacao-por-cartucho) para uma versão do firmware mais recente na mesma coluna se seguir as instruções indicadas.

Selecione a versão especifica que está a usar aqui:

| De | Para | Sem Browser | Com Browser |
|:-:|:-:|:-:|:-:|
| 1.0.0 | 1.1.0 | + [(4.X.X ou 6.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (MSET)](Decrypt9-(MSET)) | - |
| 2.1.0 | 2.2.0 | + [(4.X.X ou 6.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (MSET)](Decrypt9-(MSET)) | + *2.1.0-4:* [ctrtransfer do firm 9.2.0](ctrtransfer-do-firm-9.2.0)<br>**ou**<br> + [(4.X.X para 8.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 3.0.0 | 3.0.0 | + [(4.X.X ou 6.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (MSET)](Decrypt9-(MSET)) | + [(4.X.X para 8.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 4.0.0 | 4.5.0 | + [Decrypt9 (MSET)](Decrypt9-(MSET)) | + [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 5.0.0 | 5.1.0 | + [(6.X.X) Atualização por cartucho](Atualizacao-por-cartucho) e depois [Decrypt9 (MSET)](Decrypt9-(MSET)) | + [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 6.0.0 | 6.3.0 | + [Decrypt9 (MSET)](Decrypt9-(MSET)) | + [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 7.0.0 | 7.2.0 | + [(9.0.0 para 10.7.0) Atualização por cartucho](Atualizacao-por-cartucho) | + [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 8.0.0 | 8.1.0 | + [Atualização por cartucho entre 9.0.0 e 10.7.0](Atualizacao-por-cartucho) <br>**ou**<br>+ *Apenas EUR / JPN / USA:* [NTR e Cubic Ninja](NTR-e-Cubic-Ninja) | + [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 9.0.0 | 9.2.0 | + [Homebrew Launcher (Sem Browser)](Homebrew-Launcher-(Sem-Browser))) | + [Homebrew Launcher (Browser)](Homebrew-Launcher-(Browser)) <br>**ou**<br>+ *Exclusivo para aOld 3DS:* [Decrypt9 (Browser)](Decrypt9-(Browser)) |
| 9.3.0 | 10.7.0 | + [Homebrew Launcher (Sem Browser)](Homebrew-Launcher-(Sem-Browser)) e depois [Downgrade para 9.2.0 Downgrade](Downgrade-para-9.2.0) | + [Homebrew Launcher (Browser)](Homebrew-Launcher-(Browser)) e depois [Downgrade para 9.2.0 Downgrade](Downgrade-para-9.2.0) |
| 11.0.0 | 11.0.0 | + [Downgrade do Firmware](Downgrade-do-Firmware/), depois [Homebrew Launcher (Sem Browser)](Homebrew-Launcher-(Sem-Browser)) e depois [Downgrade para 9.2.0 Downgrade](Downgrade-para-9.2.0) | + [Downgrade do Firmware](Downgrade-do-Firmware/), depois [Homebrew Launcher (Browser)](Homebrew-Launcher-(Browser)) e depois [Downgrade para 9.2.0 Downgrade](Downgrade-para-9.2.0) |
