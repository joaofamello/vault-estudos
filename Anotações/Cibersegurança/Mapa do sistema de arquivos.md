Tags: [[Linux]] | [[Malware]] | [[Para consultar]]

Diretórios do linux que importam:

| Diretório                | O que guarda                                                     | Por que interessa a quem investiga                                                                               |
| ------------------------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `/`                      | A raiz: todo o resto fica dentro dela                            | É o ponto de partida das buscas no disco inteiro (`find /`)                                                      |
| `/etc`                   | As configurações do sistema e dos serviços                       | Contas (`/etc/passwd`), senhas (`/etc/shadow`), regras do `sudo`, agendamentos (`/etc/cron.d`), SSH (`/etc/ssh`) |
| `/home`                  | As pastas pessoais dos usuários (`/home/loja`)                   | Histórico de comandos, chaves SSH (`~/.ssh`), arquivos de login (`~/.profile`)                                   |
| `/root`                  | A pasta pessoal do `root`, o administrador                       | Só o root entra; um invasor com root pode esconder coisas aqui                                                   |
| `/tmp` e `/var/tmp`      | Arquivos temporários; qualquer usuário pode gravar               | Lugar preferido para deixar programas de ataque                                                                  |
| `/var/log`               | Os registros (logs) do sistema                                   | A "câmera de segurança": `auth.log` mostra logins e uso do `sudo`                                                |
| `/opt`                   | Programas opcionais, instalados à parte                          | Uma pasta oculta aqui (como `/opt/.cache`) é suspeita                                                            |
| `/usr/bin` e `/usr/sbin` | Os programas do sistema (`ls`, `ps`, `top`...)                   | Onde ficam as versões verdadeiras das ferramentas                                                                |
| `/usr/local/bin`         | Programas instalados pelo administrador                          | Um programa estranho aqui merece investigação                                                                    |
| `/proc`                  | Não está no disco: é o kernel mostrando os processos em execução | A "fonte da verdade" sobre o que está rodando (Aula 3)                                                           |
| `/dev`                   | Os dispositivos, tratados como arquivos                          | `/dev/null` é a "lixeira": tudo o que vai para lá some                                                           |
| `/boot`                  | O que o sistema precisa para ligar                               | Raramente mexemos                                                                                                |
