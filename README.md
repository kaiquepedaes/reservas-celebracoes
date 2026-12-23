# Sistema de Agendamento de Celebrações

Aplicativo web gratuito para agendamento de participantes em escala semanal de celebrações religiosas, funcionando com **Google Planilhas + Google Apps Script + GitHub Pages**.

Cada celebração possui exatamente **4 vagas disponíveis**. O participante reserva apenas a vaga para a data e horário (sem escolher função específica). A Coordenação distribui as funções posteriormente.

**Regra do dia litúrgico:** no autoatendimento público, cada pessoa pode se inscrever em no máximo **1 celebração por dia litúrgico** (até 7 por semana). **Exceção:** no sábado, a missa das 06h30 e a das 19h00 têm liturgias diferentes (ambas permitidas), mas a missa de sábado às 19h00 é dominical e impede reservar qualquer missa de domingo. **Na aba Coordenação**, o coordenador pode incluir manualmente a mesma pessoa em mais de uma missa no mesmo dia ou em mais de uma missa dominical (respeitando o limite de 4 vagas por celebração).

---

## Arquivos deste pacote

| Arquivo | Para que serve |
| --- | --- |
| `planilha_banco_reservas_celebracoes.xlsx` | Banco de dados pronto para importar no Google Drive e abrir no Google Planilhas. |
| `Code.gs` | Backend Google Apps Script (regras de negócio, `LockService`, autenticação com hash SHA-256). |
| `index.html` | Front-end completo e responsivo para publicar no GitHub Pages. |
| `README.md` | Este guia passo a passo. |

---

## Etapa 1 e 2 — Importar a planilha no Google Drive e configurar o Apps Script

1. Acesse [drive.google.com](https://drive.google.com) com a conta Google da Coordenação.
2. Clique em **+ Novo** → **Upload de arquivo** e envie `planilha_banco_reservas_celebracoes.xlsx`.
3. Dê um duplo clique no arquivo enviado. No topo, clique em **Abrir com** → **Google Planilhas**.
4. Depois de aberto, clique em **Arquivo** → **Salvar como Planilhas Google** (isso converte definitivamente para Google Planilhas).
5. Confira se as abas existem exatamente com estes nomes:
   - `Celebracoes` (`id`, `data`, `horario`, `descricao`, `capacidade`, `ativo`, `criado_em`)
   - `Reservas` (`id`, `celebracao_id`, `nome`, `telefone`, `status`, `criado_em`, `atribuicao`)
   - *(Atribuições fixas definidas pela Coordenação após a reserva: `ANIMAÇÃO`, `PRIMEIRA LEITURA`, `SALMO`, `SEGUNDA LEITURA` e `ORAÇÕES`)*
   - `Administradores` (`email`, `pin_hash`, `ativo`)
   - `Leia-me`
6. **Importante (LGPD):** mantenha esta planilha **PRIVADA**. Nunca compartilhe o link da planilha com os participantes.
7. No menu superior da planilha, clique em **Extensões** → **Apps Script**.
8. Apague todo o conteúdo existente no arquivo `Código.gs` e cole o conteúdo completo do arquivo `Code.gs` deste pacote.
9. Clique no ícone de **Salvar** (ou `Ctrl + S`).
10. Na barra superior, no seletor de funções (ao lado de "Depurar"), escolha **`setup`** e clique em **Executar**.
11. Na janela de autorização:
    - Clique em **Revisar permissões**.
    - Escolha sua conta Google.
    - Clique em **Avançado** → **Acessar [nome do projeto] (não seguro)** → **Permitir**.
12. Para cadastrar o primeiro administrador com senha criptografada:
    - No código `Code.gs`, localize a função `cadastrarPrimeiroAdmin()`.
    - Substitua o e-mail e a senha pelos dados reais da Coordenação.
    - Salve (`Ctrl + S`), selecione **`cadastrarPrimeiroAdmin`** no seletor de funções e clique em **Executar**.
    - Confira na aba `Administradores` se o campo `pin_hash` começou com `sha256$...`.
    - **Boa prática:** apague a senha do texto do código e salve novamente.

---

## Etapa 3 — Publicar o Google Apps Script como Web App

1. No editor do Apps Script, clique em **Implantar** (canto superior direito) → **Nova implantação**.
2. Clique no ícone de engrenagem ao lado de "Selecionar tipo" e escolha **App da Web**.
3. Preencha exatamente assim:
   - **Descrição:** `API Reservas Celebrações v1`
   - **Executar como:** **Eu** (proprietário da planilha)
   - **Quem pode acessar:** **Qualquer pessoa**
4. Clique em **Implantar**.
5. Copie a **URL do app da Web** (termina em `/exec`). Guarde essa URL!

> **Atenção:** Sempre que você alterar o `Code.gs` no futuro, use **Implantar** → **Gerenciar implantações** → editar (ícone de lápis) → **Nova versão** → **Implantar** para manter a mesma URL `/exec`.

---

## Etapa 4 — Publicar no GitHub Pages

1. Acesse [github.com](https://github.com) e crie uma conta gratuita (se ainda não tiver).
2. Clique em **New repository** (Novo repositório).
3. Nome sugerido: `reservas-celebracoes`. Deixe marcado como **Public** e clique em **Create repository**.
4. Clique em **uploading an existing file** e envie os arquivos `index.html` e `README.md`.
   - Antes de enviar, abra `index.html` em um editor de texto e confirme que a linha `const APPS_SCRIPT_URL = "..."` contém a sua URL terminada em `/exec`.
5. Clique em **Commit changes**.
6. No repositório, clique em **Settings** → **Pages** (menu lateral esquerdo).
7. Em **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `(root)`
   - Clique em **Save**.
8. Aguarde cerca de 1 a 2 minutos e recarregue a página. O GitHub exibirá o link público permanente (exemplo: `https://seu-usuario.github.io/reservas-celebracoes/`).
9. Compartilhe esse link nos grupos do WhatsApp da comunidade!

---

## Etapa 5 — Checklist dos 12 testes obrigatórios

Execute na ordem para validar tudo antes de divulgar:

1. [ ] Acessar a aba **Coordenação**, entrar com seu e-mail e senha e cadastrar uma celebração.
2. [ ] Efetuar a **1ª reserva** (deve restar 3 de 4 vagas).
3. [ ] Efetuar a **2ª reserva** (deve restar 2 de 4 vagas).
4. [ ] Efetuar a **3ª reserva** (deve restar 1 de 4 vagas — "Última vaga").
5. [ ] Efetuar a **4ª reserva** (deve ficar 0 de 4 — "INDISPONÍVEL").
6. [ ] Tentar efetuar a **5ª reserva**.
7. [ ] Confirmar que a **5ª reserva foi bloqueada** (botão desabilitado e validação no servidor).
8. [ ] Na Coordenação, **cancelar uma reserva**.
9. [ ] Voltar à página pública e confirmar que a **vaga voltou a ficar disponível**.
10. [ ] Tentar **duplicar uma reserva** usando o mesmo telefone na mesma celebração ou no mesmo dia litúrgico (deve bloquear). Confirmar que sábado 06h30 + sábado 19h00 é permitido, e que sábado 19h00 + domingo é bloqueado.
11. [ ] Abrir em dois celulares diferentes e confirmar a última vaga ao mesmo tempo (o `LockService` impede ultrapassar 4).
12. [ ] Adicionar um **segundo coordenador** e testar o login individual e a desativação.

---

## Segurança e LGPD

- As senhas administrativas nunca são salvas em texto puro: o sistema grava `sha256$salt$hash`.
- A API pública retorna apenas a data, horário, descrição e quantidade de vagas restantes — **nunca** exibe nomes ou telefones dos participantes.
- A planilha permanece privada, acessível apenas aos responsáveis autorizados.
