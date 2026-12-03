# ISSUE-031 — Facilitar o acesso ao guia de administração de ex-alunos

**Estado:** Concluída

**Área:** Documentação operacional

## Contexto

A ISSUE-021 implementou os comandos administrativos de ex-alunos por SSH. O
procedimento está no guia de deploy, acessível pelo README principal sob o
rótulo “Implantação com Docker, Caddy e Umami”. Esse rótulo não indica onde
encontrar as instruções para consultar ou desativar um cadastro.

## Mudança proposta

Adicionar na seção “Documentação” do README principal o link “Administração de
ex-alunos — buscar, consultar, desativar e reativar”. O link deve abrir a seção
“Administração eventual de ex-alunos” do guia de deploy, que continua sendo a
referência para o procedimento.

## Critérios de aceite

- O link é visível na seção “Documentação” do README principal.
- O destino abre diretamente a seção do guia com os comandos administrativos.
- O escopo da mudança se limita à documentação.

## Resultado da implementação

O README principal agora aponta diretamente para a seção administrativa do
guia de deploy. O caminho e a âncora do link foram conferidos. As verificações
`pnpm run check`, `pnpm run lint` e `pnpm run build` passaram.
