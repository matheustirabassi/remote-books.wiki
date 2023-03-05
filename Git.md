## Commits
Para que um commit seja aprovado é necessário:

- Devem ser enviados a partir de uma branch
- Que seja assinado
- Faça parte de uma issue

### Configuração de assinatura do commit
Para que um commit seja assinado, é necessário, ao commitar, usar o parâmetro `--signoff`.

Mas para que o github aceite a modificação, precisamos gerar uma chave GPG e adicioná-la as chaves existentes na configuração da conta.

Assim, deve ser executado o comando `gpg --gen-key` e seguir as instruções.

![Imagem do comando](https://user-images.githubusercontent.com/64479165/222967828-257f875e-2bf4-478f-8c49-e3ece0557136.png)

Depois, adicionar o identificador da chave (`signingkey`) do usuário, com o comando `git config --global user.signingkey keyID`.

Assim, após a adição da chave nas configurações do git, precisamos adicioná-la ao github também. Para isso, precisamos usar a chave pública.
Para visualizar essa chave usamos o comando:

- `$ gpg --armor --export {nome da chave}`

depois da visualização, precisamos formatá-la no formato do github. Devemos adicionar a chave entre o bloco **BEGIN PGP PUBLIC KEY BLOCK** e **END PGP PUBLIC KEY BLOCK**

#### Exemplo

![image](https://user-images.githubusercontent.com/64479165/222969296-703c12ee-d5ed-43e7-8c39-099e411b331c.png)


Para mais informações, ver a [documentação do github](https://docs.github.com/pt/authentication/managing-commit-signature-verification/about-commit-signature-verification)

## Branchs
Existem dois tipos de branchs nesse projeto, as de:

- **feature**: que adicionam ou refatoram alguma funcionalidade
- **fix**: que corrigem bugs.

## Pull Request
- Devem ser feitos somente de branchs de feature ou fix

## Release
### backend-server
ainda sendo documentado...

### frontend-web
ainda sendo documentado...

