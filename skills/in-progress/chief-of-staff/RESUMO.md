# Resumo: chief-of-staff

**O que faz:** transforma a sessão em um "chefe de gabinete" com duas tarefas: delegar o trabalho a subagentes em segundo plano, instruídos com ponteiros de contexto, e lembrar o que cada um ensinou em uma wiki de páginas markdown datadas, que citam commits e sobrevivem à sessão (de preferência uma wiki compartilhada que já exista). A conversa com o usuário fica na sessão. Roda procedimentos de outras skills (`retro` em parte das sessões dos subagentes; `to-spec`, `to-tickets` e `implement-spec` para grandes blocos de trabalho). Depois de uma tarefa com atrito, oferece mudanças no ambiente: interfaces restritas, fontes de dados e correção de causas em vez de gambiarras.

**Quando usar:** quando você quer que uma sessão coordene trabalho delegado e guarde o que aprendeu para a próxima sessão.

**Como invocar:** `/chief-of-staff`. É uma skill só para o usuário (`disable-model-invocation: true`). Está em `in-progress/`, ou seja, é beta.

**Arquivos:** `SKILL.md` (original em inglês), `TRADUCAO.pt-BR.md` (tradução) e este `RESUMO.md`.

<!-- aligned-with: sha256:1f508d8ebbdbad8704bb24c5016094897a4ebbfe5804e370434b5e5fbeb59c4a -->
