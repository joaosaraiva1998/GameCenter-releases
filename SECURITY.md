# Segurança

## Reportar uma falha

Se encontrares uma falha de segurança no Game Hub, não a publiques numa Issue. Usa a opção **Report a vulnerability** neste repositório (Security > Advisories), para que seja tratada em privado.

## Verificar um instalador

Cada instalador tem um ficheiro `.sha256` com a sua impressão digital. Em PowerShell:

```powershell
Get-FileHash .\Game-Hub-Setup-X.Y.Z.exe -Algorithm SHA256
```

O valor tem de ser igual ao que está no ficheiro `.sha256` da mesma Release.

## Versões suportadas

Só a versão mais recente recebe correções de segurança.
