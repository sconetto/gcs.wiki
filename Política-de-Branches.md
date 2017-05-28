Tendo em vista a proteção e confiabilidade do código do projeto foi proposta a utilização de política de Branches.

Essa Política de Branches deverá guiar os desenvolvedores na forma de organização de suas contribuições ao repositório.

Branches

**master** - Branch principal do repositório onde será permitida somente a integração de software consolidado e testado. Essa branch será exclusiva para a entrega de Realeases, ou seja, um conjunto maior de funcionalidades que integram o software.

**devel** - Branch para integração de novas funcionalidades.

Essas são as duas branches principais. A branch **master** é aquela que deve permanecer estável. A **devel** é aquela onde será feita a integração com as novas funcionalidades desenvolvidas.

**_feature-<nome da feature>_** - Para cada funcionalidade deverá ser criada uma branch onde deverá agregar o nome da funcionalidade no lugar de <nome da feature>.

**_bugfix-<número da issue>_** - Para o reparo de bugs deverá ser aberta uma issue e no nome da branch deverá ser agregado o número da issue correspondente no lugar de <número da issue>. 

O passo-a-passo de criação e utilização de Branches nesse repositório será mostrado a seguir.

Para isso, imaginemos um caso onde a equipe está realizando o desenvolvimento de duas ou mais funcionalidades em paralelo. Por exemplo, suponhamos a necessidade de criação da funcionalidade **_signup_** e **_signin_** pelos usuários 1 e 2, respectivamente.

Considerando inicialmente que exista a branch **devel** criada e atualizada com a **master**.

1. Ambos os usuários devem criar uma branch a partir da **devel**.

`git checkout devel` - para garantir que a branch atual é a **devel**.

`git checkout -b feature-signup` e `git checkout -b feature-signin` - para criar e acessar as branches **_feature-signin_** e **_feature-signup_**.

2. Após o desenvolvimento das funcionalidades, adds e commits, os usuários devem fazer o merge na branch **devel**. 

O próximo passo é de extrema importância e, por isso, necessita de atenção.
Deve-se haver a organização entre os usuários 1 e 2 para que entre em um acordo sobre quem realizará o merge primeiro. Supondo-se que o usuário 1 realizará o merge primeiramente. Para isso deve-se ir para a branch **devel**.

`git checkout devel`

E então dar o comando:

`git merge signup` - para dar o merge da branch **_signup_** na branch **devel**

A partir desse momento o usuário 2 deverá realizar a atualização de sua branch **_feature-signin_** com a **devel** pois aquela está desatualizada em relação a essa. Há outras formas de se fazer isso, mas aqui, a partir da branch **_feature-signin_**, será utilizado o comando

`git pull --rebase devel` - esse comando fará com que os commits das duas branches sejam reorganizados de acordo com a data e a hora de cada um reduzindo a chance de haver conflitos na hora do merge.

Após atualizada a **_feature-signin_** dá-se o merge dessa branch na **devel**.

`git merge feature-singin`