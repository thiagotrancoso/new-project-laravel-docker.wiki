## Parte 1 - No WSL - Linux
Entre na pasta `docker/nginx` que está dentro da pasta do seu projeto.

Faça uma cópia do arquivo `default.conf`.

Renomeie a cópia para `meu-site.test.conf`. _(Mantenha a extensão `.conf`)_

Abra o arquivo `meu-site.test.conf`.

Procure as ocorrências de `localhost` e substitua por `meu-site.test`.

Salve e feche o arquivo.

## Parte 2 - No Windows
Entre na pasta `C:\Windows\System32\drivers\etc`.

Abra o arquivo `hosts` com seu editor de texto preferido em modo administrador.

No final do arquivo adicione a linha abaixo.
```
127.0.0.1    meu-site.test
```

Reinicie os containers.
```bash
docker-compose restart
```

Abra no navegador: https://meu-site.test