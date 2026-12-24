# Samuel Barbearia

Aplicativo web estático para gestão de barbearia, preparado para publicação no GitHub Pages.

## Como publicar no GitHub Pages

1. Extraia o ZIP.
2. Abra o repositório do GitHub onde deseja publicar.
3. Envie **todos os arquivos, a pasta `assets` e `manifest.webmanifest`** para a raiz do repositório, substituindo os arquivos antigos.
4. No GitHub, entre em **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**.
6. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
7. Aguarde a publicação e abra o endereço `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## O que já funciona

- Tela de abertura com foto do barbeiro em tela cheia e identidade preto/dourado. A tela avança automaticamente após 3 minutos.
- Ícone próprio para iPhone (Apple Touch Icon) e ícones PWA.
- Painel inicial com resumo de agendamentos, entradas, despesas e valores a receber.
- Cadastro de clientes.
- Agenda com data, horário, serviços e status.
- Conclusão de atendimento e criação de histórico.
- Controle de dívidas por atendimento e botão para marcar como pago.
- Registro de entradas e despesas.
- Histórico com busca e filtro por mês.
- Cadastro e edição de serviços e preços.

## Armazenamento — importante

Esta primeira versão salva os registros no armazenamento local do navegador (`localStorage`). Portanto:
- os dados ficam neste navegador e neste aparelho;
- abrir o app em outro aparelho ou navegador não sincroniza os registros;
- limpar os dados do navegador pode apagar os registros.

Para sincronizar celulares e computadores, será necessário conectar um banco de dados online e implementar autenticação. Isso pode ser feito numa próxima etapa, antes de usar o sistema como registro definitivo da barbearia.

## Observação

Os preços dos quatro serviços iniciais começam em R$ 0,00 para serem ajustados dentro da tela **Serviços**.
