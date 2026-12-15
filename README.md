# PILOTO — download

Instalador do **PILOTO Central** para Windows 10/11 (64 bits). Versão de teste 0.2.1.

Download: [PILOTO-Central-Setup.exe](PILOTO-Central-Setup.exe)

## Verificar o arquivo (recomendado)

O instalador ainda não tem assinatura digital de editor, por isso o Windows pode mostrar "editor desconhecido".
Para ter certeza de que o arquivo é o original, confira o código SHA-256 no PowerShell:

```
Get-FileHash .\PILOTO-Central-Setup.exe -Algorithm SHA256
```

O resultado deve ser exatamente:

```
27509d79319dd448876d42d5888c4207e2ae67bee65a46087921130b8d041daa
```
