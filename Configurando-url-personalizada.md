## Parte 1 - No WSL - Linux
Entre na pasta `nginx` que está dentro da pasta do seu projeto
```
cd ~/projetos/meu_projeto/nginx
```

Faça uma cópia do arquivo `default.conf`
```
cp default.conf meu-site.test.conf
```
> Mantenha a extensão `.conf`

Abra o arquivo
```
nano meu-site.test.conf
```

Procure as ocorrências de `localhost` e substitua por `meu-site`
Salve e feche o arquivo

## Parte 2 - No Windows
Entre na pasta abaixo
```
C:\Windows\System32\drivers\etc
```

Abra o arquivo `hosts` com seu editor de texto preferido em modo administrador

No final do arquivo adicione a linha abaixo
```
127.0.0.1    meu-site.test
```

Reinicie os containers
```bash
docker-compose restart
```

Abra no navegador: https://meu-site.test