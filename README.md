# Plataforma Trekker Trek Brasil — Especificação Funcional

> **Para quem é este documento:** para você, que solicitou a plataforma, validar se tudo que precisa está contemplado. Não é manual técnico — é a descrição do que o sistema fará.
>
> **O que pedimos de você:** ler, marcar o que falta ou está diferente do esperado, e responder os pontos da seção **"O que precisa da sua validação"** ao final.

---

## 1. Visão geral

A plataforma Trekker Trek Brasil é um sistema para gerenciar tudo que hoje vive em planilhas, PDFs e Google Forms separados:

| Hoje | Será |
|---|---|
| Ficha de sócio em PDF preenchida à mão e digitalizada | Cadastro digital direto no site |
| Pagamento da anuidade controlado fora do sistema | Cobrança automática (PIX, boleto, cartão) integrada |
| Inscrição em etapa via Google Forms diferentes por etapa | Formulário único dentro do site, com pagamento embutido |
| Conferência manual de quem está em dia | Painel mostra regularidade em tempo real |
| Dinheiro de etapa entrando em conta única | Dinheiro vai direto para a conta da associação responsável pela cidade |

A plataforma terá **um site público** com calendário e regulamentos, **uma área do associado** logada para tudo que envolve o sócio, e **um painel administrativo** para a federação e organizadores operarem.

---

## 2. Resumo do que o sistema vai fazer

- Cadastrar e manter atualizados todos os sócios da ABTT.
- Cobrar a anuidade automaticamente (com lembretes antes do vencimento).
- Cadastrar equipes, tratores e pilotos vinculados a sócios.
- Permitir inscrição em etapas com pagamento automático.
- Bloquear inscrição se o sócio não está com cadastro atualizado e anuidade em dia (para as categorias que exigem).
- Enviar dinheiro da etapa para a conta da associação local responsável.
- Mostrar dashboards de regularidade, financeiro e operação por etapa.
- Exportar listas oficiais de inscritos para os organizadores.
- Gerar versão digital, com validade legal, da Ficha de Sócio e da Ficha de Inscrição.
- Permitir que a federação adicione cidades, etapas, categorias e contas bancárias **sem precisar de programador**.

---

## 3. Quem usa o sistema

| Perfil | O que faz no sistema |
|---|---|
| **Visitante** (qualquer pessoa) | Vê o site público: calendário de etapas, regulamentos, fotos. |
| **Sócio / Piloto** | Faz seu cadastro, paga anuidade, gerencia equipe e tratores, se inscreve em etapas, vê histórico. |
| **Organizador da etapa** | Vê inscritos das suas cidades, exporta listas oficiais, faz check-in / coleta de assinatura presencial. |
| **Financeiro (tesouraria)** | Acompanha pagamentos por conta, faz conciliação, autoriza reembolsos, exporta relatórios contábeis. |
| **Diretoria / Federação** | Define preços, abre temporada, cria/edita cidades, etapas, categorias, contas bancárias. |
| **Super admin (TI)** | Configuração técnica, gerenciamento de roles. |

> Observação: **um sócio é piloto automaticamente** quando vinculado a uma equipe ativa. Não precisa cadastro separado.

---

## 4. Como o sócio usa o sistema (jornada)

### 4.1 Primeira vez (novo sócio)

1. Acessa o site, clica em "Quero ser sócio".
2. Cria conta com e-mail + senha; confirma e-mail.
3. Preenche a **Ficha de Sócio digital** (todos os campos do PDF atual: nome, endereço, CPF/RG, profissão, estado civil, cônjuge, filhos, etc.). CEP busca o endereço sozinho.
4. Lê e aceita o estatuto vigente (registro legal versionado).
5. Vai para tela "Pagar anuidade" — escolhe PIX, boleto ou cartão.
6. Pagamento confirmado → recebe **número de sócio sequencial** (igual ao "Sócio Nº" do PDF, mas atribuído automaticamente).
7. Sistema gera o PDF oficial da Ficha de Sócio (idêntico ao layout atual) e envia por e-mail. Também fica guardado no histórico do sócio.
8. Pronto, está apto a cadastrar equipe e se inscrever em etapas.

### 4.2 Sócio já existente — virada de temporada

1. Faz login. Sistema mostra "Atualize seu cadastro para a temporada 2026".
2. Tela mostra os dados que já temos com badges ✅ por bloco. Ele só edita o que mudou.
3. Confirma → cadastro marcado como atualizado para o ano.
4. Vai para "Pagar anuidade 2026". Mesmo fluxo de pagamento.
5. Liberado para inscrições da temporada.

### 4.3 Cadastro de equipe

1. "Minhas equipes" → "Adicionar equipe".
2. Cadastra o trator: nome, marca/modelo, motor (marca, turbo/aspirado, combustível), nº de cilindros, potência aproximada, peso, fotos.
3. Adiciona pilotos (sócios) e mecânicos (com nome + CPF — não precisam ser sócios).
4. Cadastra a CNH dos pilotos com data de validade. Sistema avisa quando estiver perto de vencer.
5. Equipe está pronta para inscrever em etapas.

### 4.4 Inscrição em uma etapa

1. Acessa "Etapas" → escolhe a etapa (ex.: Holambra 1ª Etapa 2026) → "Inscrever".
2. Sistema verifica antes de tudo:
   - Cadastro atualizado? Se não, redireciona para atualizar.
   - Anuidade em dia? Se não, redireciona para pagar.
   - Tem equipe ativa? Se não, redireciona para criar.
3. **Wizard em 8 passos**:
   - Passo 1: escolhe qual equipe vai correr.
   - Passo 2: escolhe **categorias (até 3)** e a **faixa de peso** dentro de cada categoria.
   - Passo 3: confirma quais pilotos correm em qual categoria.
   - Passo 4: confirma mecânicos / apoio (até 2 padrão; pode adicionar 1 extra para essa etapa).
   - Passo 5: confere os dados do trator (atualiza se mudou).
   - Passo 6: confirma quantas pessoas vão à confraternização (0 a 6).
   - Passo 7: lê e aceita os 3 termos digitais (inspeção técnica, responsabilidade civil, ciência da assinatura presencial).
   - Passo 8: revisa total, escolhe forma de pagamento, paga.
4. Pagamento confirmado → recebe **voucher digital** com tudo declarado + QR de verificação. Esse voucher leva impresso/no celular para a portaria do evento.
5. Na portaria, assina presencialmente o voucher (regra atual da federação) e a foto/scan sobe na conta do sócio.

### 4.5 Acompanhamento

Tela "Minhas inscrições" mostra: próximas etapas, pendentes de pagamento, histórico, kit prometido em cada (registro imutável do que foi prometido na inscrição).

---

## 5. Anuidade × Inscrição — duas cobranças diferentes

Esta é a separação mais importante, e o sistema deixa **muito clara** a diferença:

| | **Anuidade** | **Inscrição em etapa** |
|---|---|---|
| O que é | Filiação anual à ABTT | Pagamento para competir em uma etapa específica |
| Quem cobra | A própria ABTT | A associação local responsável pela cidade da etapa |
| Quando | 1 vez por ano (temporada) | A cada etapa em que vai correr |
| Quem precisa pagar | Quem é sócio (obrigatório para certas categorias) | Toda equipe que vai competir |
| Para onde vai o dinheiro | Para a **conta da ABTT** | Para a **conta da associação da cidade** |
| Documento gerado | Ficha de Sócio digital (PDF) | Voucher de inscrição (PDF com QR) |

> **Importante:** o sistema trata cada **conta destinatária** como uma "carteira" igual. A ABTT é apenas mais uma carteira no sistema, com uma marcação dizendo "esta recebe a anuidade". Se um dia a federação quiser mover essa marcação para outra conta, é só clicar — sem reprogramação.

---

## 6. Cidades e etapas

### 6.1 Cidades atendidas hoje

| Cidade | UF | Conta destinatária |
|---|---|---|
| Holambra | SP | Associação local de Holambra |
| Paranapanema | SP | Associação local de Paranapanema |
| Guarapuava | PR | Associação local de Guarapuava |
| Castro | PR | Associação local de Castro |
| Arapoti | PR | Associação local de Arapoti |

**Adicionar nova cidade no futuro** é uma tarefa de painel: a diretoria entra em "Cidades", clica "Nova", informa nome, UF, e seleciona/cadastra a conta da associação local. Pronto. **Sem programador.**

### 6.2 Múltiplas etapas por cidade

Cada cidade pode ter quantas etapas a federação quiser na mesma temporada. Exemplo já previsto:
- Holambra 1ª Etapa (06–07 de junho 2026)
- Holambra 2ª Etapa (data a definir)

Cada etapa tem **regulamento próprio**, **datas próprias**, **lotes de preço próprios** e **pagamentos independentes**. Inscrever-se na 1ª não garante nada na 2ª.

### 6.3 Lotes de preço

Reproduzindo o modelo atual (exemplo Holambra):
- **Lote 1** (até 29/05/2026): R$ 350 por categoria
- **Lote 2** (a partir de 30/05/2026): R$ 500 por categoria

A diretoria configura quantos lotes quiser em cada etapa, com datas e valores próprios. Pode até ter lote específico para uma categoria (ex.: "Agrícola sai mais barato no Lote 1").

---

## 7. Categorias e faixas de peso

### 7.1 Categorias atuais

| Categoria | Anuidade ABTT obrigatória? |
|---|---|
| Livre | ✅ Sim |
| Pro Stock | ✅ Sim |
| Super Diesel | ✅ Sim |
| Super Agrícola | ✅ Sim |
| Agrícola | ❌ Opcional |

> A obrigatoriedade da anuidade é um **interruptor por categoria** no painel admin. Se a federação resolver mudar, é só ligar/desligar — sem reprogramação. O mesmo vale para criar categoria nova ou desativar uma.

### 7.2 Faixas de peso (subcategorias)

Cada categoria tem suas faixas de peso (em kg). Inscrição é sempre em **categoria + faixa**:

| Categoria | Faixas de peso (kg) |
|---|---|
| Agrícola | 2500, 3500, 4500, 5500, 6500, 7500 |
| Super Agrícola | 3000, 3500, 4500, 5500, 6500, 7500 |
| Pro Stock | 4500, 5500 |
| Super Diesel | 4500 |
| Livre | 2600, 2800, 3000, 3600, 4400 |

Diretoria adiciona/remove faixas pelo painel.

### 7.3 Limite por equipe

Cada equipe (trator) pode se inscrever em até **3 categorias** na mesma etapa. Limite configurável por etapa.

---

## 8. Kits de equipe (credenciais e ingressos)

Quando a equipe paga a inscrição, ela tem direito a um "kit" de credenciais e ingressos — exatamente como hoje. Os kits ficam **congelados no momento da inscrição** (se a federação mudar o kit depois, quem já pagou recebe o que foi prometido).

### Kit padrão (Livre / Pro Stock / Super Diesel / Super Agrícola)
- Acesso à pista: piloto(s) + 2 mecânicos/apoio
- 4 ingressos VIP
- 6 ingressos por dia de evento
- 1 credencial de veículo na pista
- 1 credencial de estacionamento

### Kit Agrícola / Super Agrícola
- Acesso à pista: piloto(s) + 1 mecânico/apoio
- 2 ingressos VIP
- 3 ingressos por dia de evento
- 1 credencial de veículo na pista
- 1 credencial de estacionamento

### Kit "Associado em dia que não compete"
- 1 acesso à pista
- 4 ingressos VIP
- 6 convites por dia

> Convites são **por equipe (trator)**, não por piloto. Inscrever 3 categorias com o mesmo trator = 1 kit, não 3.

---

## 9. Pagamentos

### 9.1 Formas de pagamento

- **PIX** (com QR Code, aprovação em segundos)
- **Boleto bancário**
- **Cartão de crédito** (com a possibilidade de parcelar, conforme regra a definir)

### 9.2 Para onde vai o dinheiro

- **Anuidade** → conta da ABTT.
- **Inscrição em etapa** → conta da associação local da cidade.

Cada conta é cadastrada uma vez no sistema (com dados bancários e chave Pix), e pode ser editada / desativada / trocada pela diretoria. Adicionar uma conta nova de uma associação nova é tão simples quanto adicionar uma cidade.

### 9.3 Provedor de pagamentos

A plataforma vai usar a **ASAAS** como gateway. Cada associação local tem sua **subconta** ASAAS própria — ou seja, o dinheiro **cai diretamente** na conta da associação (sem passar pela ABTT). Cada associação tem visibilidade fiscal do que recebeu.

> Se um dia houver troca de gateway, a arquitetura permite trocar sem reescrever o sistema.

### 9.4 Conciliação

O sistema verifica diariamente se o que está marcado como pago no sistema bate com o que entrou na conta ASAAS. Discrepâncias aparecem no painel financeiro para ação manual.

---

## 10. Documentos digitais

### 10.1 Ficha de Sócio digital

Substitui o PDF "Inscricao-abtt.pdf". Mesmos campos, mesmo layout oficial. Ao finalizar, sistema gera o PDF idêntico, com:
- Marca d'água "Documento digital — assinado eletronicamente em [data/hora] via plataforma ABTT"
- Hash de integridade SHA-256
- URL pública de verificação (`/verificar/{código}`) — qualquer pessoa pode conferir a autenticidade

PDF fica arquivado e disponível para download a qualquer momento.

### 10.2 Ficha de Inscrição em etapa digital

Substitui os Google Forms atuais. Wizard em 8 passos (descrito em §4.4). Ao confirmar pagamento, gera o **voucher** com todos os dados declarados, kit a receber, QR de verificação.

### 10.3 Termos versionados

Todos os textos legais (estatuto, termo de inspeção técnica, termo de responsabilidade) ficam versionados. Quando a federação muda um texto, vira nova versão. Quem aceitou versão antiga continua válido **na época**, e se houver impacto, sistema pede re-aceite.

Toda aceitação registra: ID do termo, versão, hash do texto, data/hora, IP, navegador. Imutável.

### 10.4 Assinatura presencial residual

A federação ainda exige assinatura presencial na retirada da pulseira. O voucher digital pode ser impresso ou exibido no celular, e o operador da portaria coleta a assinatura física. A foto/scan do voucher assinado sobe no sistema. Quando a federação topar 100% digital, basta um clique no painel para desligar essa exigência.

---

## 11. Painel administrativo (dashboard)

### 11.1 Tela inicial do admin

Cards grandes com:
- Total de associados e percentual em dia na temporada
- Anuidades pagas vs. pendentes
- Etapas abertas no momento
- Inscrições nas últimas 24h
- Receita do mês por carteira
- Lista de pagamentos com falha (ação rápida)

### 11.2 Tela de Associados

Lista filtrada por status ("em dia", "cadastro pendente", "inadimplente"), categoria, UF. **Coluna "regularidade" com semáforo 🟢🟡🔴** — encontra rapidamente quem está irregular. Click no associado → perfil completo (cadastro, equipes, histórico de pagamento, log de auditoria).

### 11.3 Tela de cada Etapa

Painel da etapa mostra:
- KPIs: total de inscritos, receita, lote vigente, ocupação por categoria
- Lista completa de inscritos com filtros
- Botão "Exportar lista oficial" (PDF + CSV) — pronta para o organizador
- Aba de pagamentos
- Aba de kits (totalização do que precisa ser emitido em credenciais)

### 11.4 Tela do Financeiro

Aba por carteira (uma para ABTT, uma para cada cidade). Em cada uma:
- Saldo, recebido no mês, pendente, taxa do gateway, líquido
- Conciliação (lista de divergências)
- Reembolsos
- Export contábil em CSV no formato que o contador pedir

### 11.5 CRUDs administrativos

Telas simples para criar/editar/desativar:
- Cidades
- Carteiras (contas destinatárias)
- Categorias (com toggle de "exige anuidade")
- Faixas de peso
- Kits de equipe
- Etapas, lotes de preço, regulamento
- Temporadas

### 11.6 Auditoria

Tela de busca em todas as ações importantes do sistema: quem fez, quando, antes/depois. Útil para resolver dúvidas ("por que esse pagamento foi marcado como pago?").

---

## 12. Acessos e permissões (resumo)

| | Sócio | Organizador da etapa | Financeiro | Diretoria |
|---|:-:|:-:|:-:|:-:|
| Ver e editar próprio cadastro | ✅ | ✅ | ✅ | ✅ |
| Pagar própria anuidade | ✅ | ✅ | ✅ | ✅ |
| Inscrever equipe em etapa | ✅* | ✅ | ✅ | ✅ |
| Ver inscritos das próprias cidades | – | ✅ | ✅ | ✅ |
| Ver inscritos de qualquer etapa | – | – | ✅ | ✅ |
| Exportar lista oficial | – | ✅ | ✅ | ✅ |
| Ver financeiro de todas as carteiras | – | – | ✅ | ✅ |
| Autorizar reembolso | – | – | ✅ | ✅ |
| Cadastrar cidade / etapa / categoria | – | – | – | ✅ |
| Cadastrar carteira / banco | – | – | ✅ | ✅ |
| Mudar regulamento e termos | – | – | – | ✅ |

> *Sócio só inscreve se cumprir cadastro atualizado + anuidade em dia (quando exigido pela categoria).

> Organizador é vinculado a uma ou mais cidades — vê só os dados das cidades que organiza.

---

## 13. O que está incluído na primeira entrega (MVP)

✅ Cadastro de associado com fluxo de atualização anual
✅ Pagamento de anuidade (PIX, boleto, cartão) via ASAAS
✅ Cadastro de equipes, tratores, mecânicos, pilotos, CNH
✅ Inscrição em etapa com até 3 categorias × faixa de peso
✅ Pagamento de inscrição direcionado à carteira da cidade
✅ Bloqueio: sem cadastro atualizado e anuidade em dia → sem inscrição (nas categorias que exigem)
✅ Painel admin com regularidade, financeiro e operação por etapa
✅ CRUD dinâmico de cidades, etapas, categorias, faixas de peso, kits, carteiras
✅ Webhook ASAAS com confirmação automática
✅ Lista oficial de inscritos exportável (PDF/CSV)
✅ Geração de PDF oficial da Ficha de Sócio
✅ Voucher digital de inscrição com QR
✅ Aceite digital de termos versionado

---

## 14. O que fica para depois (V2 e além)

Não estão incluídos no MVP, mas são previstos no roadmap:

- 📱 App mobile nativo
- ⏱️ Cronometragem e resultados ao vivo
- 🛒 Loja de produtos oficiais
- 📺 Streaming integrado
- 🏆 Sistema de pontuação do circuito (ranking)
- 📲 Check-in via QR Code na portaria (substitui assinatura presencial)
- 🧾 Emissão automática de NFS-e por município
- 🔍 Validação automática de elegibilidade do trator por regulamento

---

## 15. O que precisa da sua validação

Os pontos abaixo afetam regras do sistema. Sem decisão clara, ficamos com o "default razoável" — mas é melhor você responder.

| # | Pergunta | Default sugerido |
|---|---|---|
| 1 | A anuidade é por **ano-calendário** (jan a dez) ou **rolling 12 meses** a partir do pagamento? | Ano-calendário |
| 2 | Sócio inadimplente passa por estados intermediários antes de ficar bloqueado? (ex.: notificação a 30, 15, 0 dias do vencimento) | Sim, com 3 lembretes |
| 3 | Qual lote vale: o da **data da inscrição** ou da **data da confirmação do pagamento**? | Data da confirmação do pagamento |
| 4 | Reembolso de etapa cancelada: regra fixa (100%? 50%?) ou caso a caso? | Caso a caso |
| 5 | Equipe com vários pilotos: 1 cadastro de equipe **por temporada** ou **por etapa**? | Por temporada |
| 6 | Cartão de crédito permite parcelamento? Em quantas vezes? | A definir com financeiro |
| 7 | Quanto tempo guardamos documentos pessoais (CPF, RG, endereço) após desfiliação? | 5 anos (regulatório) |
| 8 | Quem recebe e-mail quando uma inscrição é confirmada? Só o sócio? Sócio + organizador da etapa? | Sócio + organizador |
| 9 | Pagamentos no cartão recusado: limite de tentativas antes de bloquear? | 3 tentativas / 24h |
| 10 | Convites VIP/pista: o sistema só conta? Ou também emite QR de check-in? | Só conta no MVP; QR no V2 |
| 11 | Documentos do trator (foto, ficha técnica) — armazenamos? por quanto tempo? | Sim, enquanto trator estiver ativo |
| 12 | Texto exato dos 3 termos digitais (inspeção técnica, responsabilidade, ciência presencial) — você tem ou precisamos do jurídico? | A obter |
| 13 | A federação aceita a assinatura digital da Ficha de Sócio com validade legal, ou ainda quer assinatura presencial em algum momento? | Aceita digital |
| 14 | Membros honorários estão isentos de anuidade? | Sim, automaticamente |
| 15 | Categoria "Constituinte" / "Contribuinte" / "Honorário" do PDF — quem decide o tipo? Diretoria? | Diretoria |

---

## 16. Cronograma estimado (em fases relativas)

> Sem datas absolutas — depende da disponibilidade da equipe de desenvolvimento. As durações são **estimativas relativas**, podem variar.

| Fase | Conteúdo | Duração relativa |
|---|---|:-:|
| **0 — Fundação** | Setup técnico, padrões de qualidade, ambientes | ~2 semanas |
| **1 — MVP** | Tudo da seção 13 funcionando ponta a ponta | ~6–8 semanas |
| **2 — V1 (operação fluida)** | Conciliação automática, reembolsos via UI, notificações por e-mail, relatórios fixos, migração dos dados antigos | ~4 semanas |
| **3 — Hardening / Launch** | Testes de carga, monitoramento, drill de migração, go-live | ~2 semanas |

**Total estimado até go-live: ~14 a 16 semanas após início.**

---

## 17. Próximos passos

1. Você lê este documento e marca dúvidas / discordâncias.
2. Responde a seção **15 — O que precisa da sua validação**.
3. A gente faz uma reunião curta para fechar pontos abertos.
4. Documento vira **versão 1.0 aprovada** e o desenvolvimento começa pela Fase 0.
5. A cada fase concluída, demonstração ao vivo do que foi feito antes de avançar.

---

> **Versão deste documento:** 0.1 (rascunho para validação)
> **Última atualização:** 08/05/2026
> **Em caso de dúvida, consulte:**
> - Esquema técnico completo: [CONTEXT.md](CONTEXT.md) e [docs/](docs/)
> - Plano executável de desenvolvimento: [spec.md](spec.md)
