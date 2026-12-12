# AGENTS.md — Gatuno-linux (perfil GitHub)

> Escopo: README de perfil da conta/organização Gatuno-linux. **Não é um projeto de código.**

## Regras

- O único artefato é [README.md](README.md); mantenha-o curto, factual e em inglês (padrão atual).
- Links para projetos devem apontar para repositórios reais e existentes; não invente recursos/versões.
- Atualize o README quando o projeto em destaque (hoje `cachy-game`) mudar de capacidade ou versão.
- Não adicione arquivos, assets ou seções de código sem necessidade; não inclua segredos ou dados pessoais.

## Validação

```bash
pandoc -f commonmark -t html -o /dev/null README.md
git diff --check
```

- Se alterar links, confira manualmente que os destinos existem (HTTP 200) antes de concluir.
- Commits pequenos e descritivos; não reescreva o histórico.
