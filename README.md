# anti-slop

Skill para agentes de código trabalharem no escopo pedido, manterem um mapa de funcionalidades do ponto de vista de quem usa e fecharem cada tarefa com evidência verificável.

## Instalação

### Codex

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/gbarra2511/anti-slop.git ~/.agents/skills/anti-slop
```

Abra uma nova sessão e invoque `$anti-slop`.

### Claude Code

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/gbarra2511/anti-slop.git ~/.claude/skills/anti-slop
```

Abra uma nova sessão e invoque `/anti-slop`.

## Uso

Use a skill para implementar ou revisar uma mudança de comportamento, corrigir um bug ou criar e atualizar o mapa de funcionalidades de um projeto. A regra de criar arquivos Markdown só quando solicitado vale durante o uso da skill. Para aplicá-la em todas as sessões, inclua a regra também nas instruções globais do seu agente.

As rotinas de mapa e verificação foram inspiradas no [pstack de Lauren Tan](https://github.com/cursor/plugins/tree/main/pstack).
