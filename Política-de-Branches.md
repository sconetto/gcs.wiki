Tendo em vista a proteção e confiabilidade do código do projeto foi proposta a utilização de política de Branches.

Essa Política de Branches deverá guiar os desenvolvedores na forma de organização de suas contribuições ao repositório.

Branches

**master** - Branch principal do repositório onde será permitida somente a integração de software consolidado e testado.

**devel** - Branch para integração de novas funcionalidades.

Essas são as duas branches principais. A branch **master** é aquela que deve permanecer estável. A **devel** é aquela onde será feita a integração com as novas funcionalidades desenvolvidas.

O passo-a-passo de criação e utilização de Branches nesse repositório será mostrado a seguir.

Para isso, imaginemos um caso onde a equipe está realizando o desenvolvimento de duas ou mais funcionalidades em paralelo. Por exemplo, suponhamos a necessidade de criação da funcionalidade **_signup_** e **_signin_** pelos usuários 1 e 2, respectivamente.

Considerando inicialmente que exista a branch **devel** criada e atualizada com a **master**.

1. Ambos os usuários devem criar uma branch a partir da **devel**.

`git checkout devel` - para garantir que a branch atual é a **devel**.

`git checkout -b signup` e `git checkout -b signin` - para criar e entrar nas branches **_signin_** e **_signup_**.

Após o desenvolvimento das funcionalidades, adds e commits, os usuários devem fazer o merge na branch **devel**. 

O próximo passo é de extrema importância e, por isso, necessita de atenção.

Deve-se haver a organização entre os usuários 1 e 2 para que entre em um acordo sobre quem realizará o merge primeiro. Supondo-se que o usuário 1 realizará o merge primeiramente. Para isso deve-se ir para a branch **devel**.

`git checkout devel`

E então dar o comando:

`git merge signup` - para dar o merge da branch **_signup_** na branch **devel**

A partir desse momento o usuário 2 deverá realizar a atualização de sua branch **_signin_** com a **devel** pois aquela está desatualizada em relação a essa. Há outras formas de se fazer isso, mas nesse aqui utilizaremos o comando

`git checkout signin`

`git pull --rebase devel`



``




Outras branches - Para o desenvolvimento de uma funcionalidade deve-se criar uma nova _branch_ para anexar o código.