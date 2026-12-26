# Segurança e verificação de downloads

## Fonte oficial

Os arquivos de instalação devem ser obtidos somente pela página de Releases deste repositório:

**https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases**

Links diretos da versão mais recente (v1.2):

- Instalador Windows: https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases/download/v1.2/FFX2-Traducao-PTBR-Setup.exe
- Pacote manual ZIP (v1.2): https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases/download/v1.2/FFX-2-Traducao-PT-BR-v1.2.zip

Não baixe de cópias reenviadas por terceiros em fóruns, Discord ou sites espelho.

## Verificação SHA-256

Cada Release informa nome, tamanho e hash SHA-256. Valores da v1.2:

```
8cba3e529fd86b17e4ece4af89d910d3752ea1f72235e1036a1d9f3ea7233d72  FFX2-Traducao-PTBR-Setup.exe
fe2cb87b577ff263f38e5f4277ccffdb03fdc73fd7c9f49e9f32b3f3ec959266  FFX-2-Traducao-PT-BR-v1.2.zip
```

No Windows, o hash pode ser conferido pelo PowerShell:

```powershell
Get-FileHash ".\FFX2-Traducao-PTBR-Setup.exe" -Algorithm SHA256
```

No Linux ou Steam Deck:

```bash
sha256sum FFX2-Traducao-PTBR-Setup.exe
sha256sum FFX-2-Traducao-PT-BR-v1.2.zip
```

## Instalador sem assinatura digital

O instalador Windows ainda não possui assinatura digital. O SmartScreen pode exibir um aviso. Confirme o hash SHA-256 antes de executar. O pacote manual (ZIP) permanece disponível como alternativa.

## Reporte de problemas de segurança

Se encontrar comportamento suspeito em arquivos obtidos pela Release oficial, abra uma issue descrevendo:

- de onde baixou o arquivo;
- hash SHA-256 calculado localmente;
- comportamento observado (antivírus, SmartScreen, arquivos inesperados).

Não publique links de downloads alternativos na issue.

## Boas práticas

- Faça backup dos saves antes de instalar qualquer mod
- Use apenas o External File Loader incluído no pacote oficial
- Remova arquivos adicionados pelo mod antes de verificar integridade na Steam
- Consulte `LEIA-ME.txt` para instalação, remoção e compatibilidade
