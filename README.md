# anti-slop skill

A Anti-slop skill serve para oferecer aos seus agentes as instruções que impedem de escrever arquivos * .md sem motivo, e o ferramental correto para entender as rotas, navegar pela sua solução e entender as FSTM.

Dê ao seu agente um mapa do produto. Quando uma melhoria muda um caminho, ele sabe onde a jornada começa, o que precisa continuar funcionando e como mostrar que a mudança deu certo.

`anti-slop` é uma skill para Codex e Claude Code que ajuda a **acompanhar as rotas e jornadas do produto conforme ele evolui**. O mapa fica junto ao código e registra quem usa a funcionalidade, por onde entra, o que deve acontecer e como conferir.

## Use para

- **Implementar melhorias** aproveitando o fluxo existente e atualizando o mapa quando uma rota, um passo ou um resultado mudar.
- **Corrigir bugs** identificando a jornada afetada e repetindo as ações que revelam o problema.
- **Revisar mudanças** conferindo os caminhos afetados e registrando o que foi observado e o que ficou pendente.
- **Criar o primeiro mapa** com as jornadas principais. O agente cria arquivos Markdown quando você pede e atualiza a documentação existente quando ela é afetada. Se você quiser um diagrama Mermaid, ele confirma antes de incluir.

## Na prática

> **Pedido** “Troque a rota `/pedidos` por `/minha-conta/pedidos` e preserve os links antigos.”

O agente localiza no mapa como a pessoa chega a **Meus pedidos**, altera a rota e registra o novo caminho e o redirecionamento. Depois, entra pelo menu da conta e abre um link antigo para conferir que ambos chegam à mesma lista. A resposta final diz quais caminhos foram exercitados e o que apareceu em cada um.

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

Para aplicar a regra de criação de Markdown em todas as sessões, inclua-a também nas instruções globais do seu agente.

As rotinas de mapa e verificação foram inspiradas no [pstack de Lauren Tan](https://github.com/cursor/plugins/tree/main/pstack).
