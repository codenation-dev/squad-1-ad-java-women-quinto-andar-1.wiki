O heroku é uma plataforma na nuvem, onde é possível realizar o deploy das nossas aplicações e ele faz todo o gerenciamento necessário.

Para utilizar o heroku, primeiramente é necessário instalar o heroku-cli. Siga as seguintes instruções: https://devcenter.heroku.com/articles/heroku-cli

Em macOs, rode no terminal o seguinte comando:
`brew tap heroku/brew && brew install heroku`

Para criar uma aplicação no heroku, basta acessar https://www.heroku.com/ e criar uma conta.
Ao logar, é possível criar a aplicação diretamente no dashboard, clicando em New > Create new app: 

![](https://i.pinimg.com/originals/ae/e9/f5/aee9f5e425b9b370a7824c2360ce08ec.png)

Então, escolha um nome que esteja disponível e clique em _Create App_.

![](https://i.pinimg.com/originals/96/76/2a/96762af9faade09f7fd9a855c024803d.png)

Foram criadas duas aplicações, uma para o front (quinto-log) e outra para o back (quinto-log-back):

![](https://i.pinimg.com/originals/f6/f4/f5/f6f4f5449989620cbf39e2910da16e90.png)

Tendo as aplicações criadas, falta fazer o deploy da aplicação.
Siga os seguintes passos:

1. No terminal, utilize o comando `heroku login` para logar na sua conta do heroku;
2. Adicione a aplicação desejada como um remote no seu projeto, usando o seguinte comando:
`git remote add quinto-log-back https://git.heroku.com/quinto-log-back.git`
3. Agora entre na branch desejada e faça o deploy para a sua aplicação: `git push quinto-log-back <sua-branch>:master`

Havendo qualquer alteração no projeto, basta realizar o deploy novamente utilizando o último passo.