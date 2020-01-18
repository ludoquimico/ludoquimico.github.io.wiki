
![](https://ludoquimico.github.io/img/avatar.png)

***


***

![](https://ludoquimico.github.io/img/logo_windows.png)![](https://ludoquimico.github.io/img/logo_winxp.png)
## **Instalação Windows 7,8 e 10**
1. Faça o donwload do arquivo de instalação;
2. Execute o arquivo e siga os passos indicados;
3. Prefira instalar na pasta "**Meus Documentos**" ou outro local que não necessite **permissões especiais de leitura e/ou gravação**.

Para atualizar a base de questões do jogo, clique como o botão direito do mouse no ícone "**Atualizar base de questões**" no Desktop ou no Menu Iniciar, conforme imagens abaixo.

![](https://ludoquimico.github.io/img/win2.png)
![](https://ludoquimico.github.io/img/win1.png)

4. Clique em "**Executar como administrador**" e aguarde a mensagem de atualização do programa.

***

![](https://ludoquimico.github.io/img/logo_linux.png)![](https://ludoquimico.github.io/img/logo_raspberry.png)
## Instalação Linux Debian e Raspbian
1. Faça o donwload do arquivo de instalação (arquivo.deb);
2. Abra o terminal de sua preferência;
3. Em modo ROOT, instale as seguintes dependências, conforme comando abaixo:

`usuário$ sudo apt-get install libphysfs1 liballegro5.2 liballegro-acodec5.2 liballegro-audio5.2 liballegro-image5.2 liballegro-physfs5.2 liballegro-ttf5.2 liballegro-video5.2 libsqlcipher0 libcurl4`

4. Ainda em modo ROOT, instale o (arquivo.deb) copiado do site, conforme comando abaixo:

`usuário$ dpkg -i arquivo.deb`

5. No terminal, em modo usuário, crie uma pasta de sua preferência;
6. Entre na pasta criada e execute o comando:

`usuário$ ludo_quimico`

O primeiro uso faz o download da base de questões para a pasta que acabou de criar. Se estiver sem Internet, você pode copiar manualmente os arquivos **ludo_quimico.dat** e **ludo_quimico.zip** que estão na pasta /usr/bin para a pasta que acabou de criar. Certifique-se que o seu usuário tem permissão para realizar essas ações.

Para novas atualizações na base de questões, pelo terminal do Linux entre novamente na pasta que você criou e execute o seguinte comando:

`usuário$ ludo_quimico --update`

Esse comando faz o donwload da última base de questões atualizada.

Qualquer problema com a instalação, entre em contato pelo e-mail manoelguerreiro@yahoo.com.br

Bom estudo e boa diversão!

_Manoel Guerreiro_

