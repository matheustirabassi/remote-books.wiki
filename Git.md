## Commits
Para que um commit seja aprovado é necessário:

- Devem ser enviados a partir de uma branch
- Que seja assinado
- Faça parte de uma issue

### Configuração de assinatura do commit
Para que um commit seja assinado, é necessário, ao commitar, usar o parâmetro `--signoff`.

Mas para que o github aceite a modificação, precisamos gerar uma chave GPG.

Para que seja criada a chave, deve ser executado o comando `gpg --gen-key`.

![Imagem do comando](https://user-images.githubusercontent.com/64479165/222967828-257f875e-2bf4-478f-8c49-e3ece0557136.png)

E depois, adicionar a chave ao github com o comando `git config --global user.signingkey keyID`

IMPORTE
Verificar a chave longa com o comando:

`$ gpg --armor --export 3AA5C34371567BD2`

Adicionar a chave GPG ao github começando com `-----BEGIN PGP PUBLIC KEY BLOCK-----` e terminando com `-----END PGP PUBLIC KEY BLOCK-----`.

#### Exemplo

> -----BEGIN PGP PUBLIC KEY BLOCK-----

> mQINBGQEr0YBEADL0pao/wcFX+8av8CkvSbj+hNuiVoKuiMWll3tcaOF2wIsF8FP
> CvY6sA66IYj3bqV5Os+xub3MM4gsNwbjPXm8bpYnHbVulEkHFVqh1vAmXxdkNJes
> abuZQ0sANjQbMMNY/nsxwKXUbiCaIp

> -----END PGP PUBLIC KEY BLOCK-----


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

