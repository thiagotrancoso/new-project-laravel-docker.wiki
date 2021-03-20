## Clonando a estrutura do projeto
Clone a estrutura do projeto
```bash
git clone git@github.com:thiagotrancoso/new-project-laravel-docker.git
```

Renomeie a pasta `new-project-laravel-docker` para o nome do seu projeto
```bash
mv new-project-laravel-docker meu_projeto
```

Entre na pasta do projeto
```bash
cd meu_projeto
```

Remova a pasta `.git` e os arquivos `.gitignore`, `README.md`
```bash
rm -rf .git .gitignore README.md
```

Abra o arquivo `docker-compose.yml` e faça a alteração abaixo
```yml
php:
  build:
    args:
      uid: 1000
      user: usuário_da_máquina_host # Altere o "usuário_da_máquina_host" para o nome de usuário da máquina host
```

> No arquivo `docker-compose.yml`, adicione ou remova serviços de acordo com sua necessidade.

## Testando
Execute os containers
```bash
docker-compose up -d --build
```

> Esta estrutura está configurada para usar SSL.  
> Caso apareça uma mensagem informando que a conexão não é particular ou segura, pode aceitar.  
> Essa mensagem aparece porque o certificado usado é auto assinado.

Abra no navegador: [https://localhost](https://localhost)

Será exibido a página do `phpinfo()`

## Instalando o Laravel
Pare os containers  
Este comando vai parar e remover os containers
```bash
docker-compose down
```

Entre na pasta do projeto remova a pasta `www`
```bash
cd meu_projeto
rm -rf www
```

Faça o download do Laravel  
O laravel ficará dentro da pasta `meu_projeto/www`
```bash
# Opção 1
curl -s https://laravel.build/www | bash

# Opção 2
composer create-project laravel/laravel www
```

Inicie os containers
```bash
docker-compose up -d --build
```

Abra no navegador: [https://localhost](https://localhost)

A aplicação padrão do Laravel deverá ser exibida

`Bora codar!!!`