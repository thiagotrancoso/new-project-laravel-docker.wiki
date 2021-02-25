## Clonando a estrutura do projeto

Clone a estrutura do projeto
```bash
git clone git@github.com:thiagotrancoso/docker.git
```

Renomeie a pasta `docker`
```bash
mv docker meu_projeto
```

Entre na pasta do projeto
```bash
cd meu_projeto
```

Remova a pasta `.git` e o arquivo `README.md`
```bash
rm -rf .git README.md
```

Abra o arquivo `docker-compose.yml` e faça a alteração abaixo
```yml
php:
  build:
    args:
      uid: 1000
      user: thiago # Altere o "thiago" para o nome de usuário da máquina host
```

> Adicione ou remova serviços de acordo com sua necessidade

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
O laravel ficará dentro da pasta `www`
```bash
curl -s https://laravel.build/www | bash
```

Inicie os containers
```bash
docker-compose up -d --build
```

Abra no navegador: [https://localhost](https://localhost)

A aplicação padrão do Laravel deverá ser exibida

`Bora codar!!!`