# OMT Receiver para Resolume Arena

**[Português (padrão)](README.md) | [English](README-EN.md)**

Plugin **Source FFGL** independente para receber vídeo pela rede usando o Open Media Transport (OMT).

Este repositório é independente do projeto Máscara MultiPainel.

## Status

Configuração inicial de compilação para Windows x64. O código-fonte é baseado na implementação OMTReceive do projeto [tomspace/ffgl-omt](https://github.com/tomspace/ffgl-omt), mantendo os avisos originais de direitos autorais e licença.

O plugin **ainda não foi compilado nem testado no Resolume Arena 7.22**. Antes de considerá-lo pronto para uso, ainda é necessário concluir uma compilação bem-sucedida no GitHub Actions e realizar um teste de conexão de rede dentro do Resolume.

## Compilação

O GitHub Actions compila o plugin quando há atualizações na branch `main`. Também é possível iniciar a compilação manualmente em **Actions → Build OMT Receiver → Run workflow**.

O fluxo de compilação utiliza:
- este repositório;
- o SDK FFGL do Resolume;
- o pacote de dependências OMT do projeto de referência.

O arquivo gerado contém `OMTReceiver.dll` e as DLLs de runtime do OMT. As instruções de instalação e teste serão adicionadas após a primeira compilação bem-sucedida.

## Observações

- Este é um plugin do tipo Source (`FF_SOURCE`), não um efeito.
- O receiver procura fontes OMT disponíveis na rede e oferece um seletor de fontes.
- As licenças de SDKs e runtimes de terceiros devem ser preservadas ao redistribuir essas dependências.
