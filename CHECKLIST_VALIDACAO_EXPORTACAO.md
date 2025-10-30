# ✅ Checklist de Validação Exaustivo - Exportação da Plataforma

**Data:** 28 de outubro de 2025  
**Versão:** 2.2.0  
**Propósito:** Validação completa antes/depois da exportação

---

## 🎯 Como Usar Este Checklist

1. **Antes da Exportação:** Marque ✅ todos os itens que funcionam
2. **Depois da Importação:** Valide novamente todos os itens
3. **Se algo falhar:** Consulte GUIA_EXPORTACAO_COMPLETO.md → Troubleshooting

---

## 📦 FASE 1: Configuração Inicial

### 1.1 Instalação de Dependências

- [ ] Executar `npm install --legacy-peer-deps`
- [ ] Sem erros de dependências
- [ ] node_modules/ criado (~403MB)
- [ ] package-lock.json atualizado

### 1.2 Variáveis de Ambiente

- [ ] `DATABASE_URL` configurado (verificar: `env | grep DATABASE`)
- [ ] PostgreSQL Database criado via Tools → Database
- [ ] `SUPABASE_URL` configurado (opcional)
- [ ] `SUPABASE_ANON_KEY` configurado (opcional)

### 1.3 Banco de Dados

- [ ] Executar `npm run db:push`
- [ ] Mensagem "[✓] Changes applied" aparece
- [ ] Sem erros de schema
- [ ] 9 tabelas criadas:
  - [ ] forms
  - [ ] form_submissions
  - [ ] completion_pages
  - [ ] form_templates
  - [ ] app_settings
  - [ ] configurations_whatsapp
  - [ ] leads
  - [ ] formulario_sessoes
  - [ ] lead_historico
  - [ ] whatsapp_labels

### 1.4 Workflow/Servidor

- [ ] Workflow "Server" configurado
- [ ] Comando: `npm run dev`
- [ ] Porta: 5000
- [ ] Servidor inicia sem erros
- [ ] Logs mostram: "✅ Server is ready!"
- [ ] Logs mostram: "✅ 4 etiquetas WhatsApp criadas automaticamente!"

---

## 🎨 FASE 2: Frontend - Plataforma de Formulários

### 2.1 Homepage (`/`)

- [ ] Página carrega sem erros
- [ ] Título "Sistema de Qualificação de Leads" visível
- [ ] Badge "Plataforma Premium" aparece
- [ ] Botão "Criar Formulário" funciona
- [ ] Botão "Ver Respostas" funciona
- [ ] 3 cards principais aparecem:
  - [ ] "Criar Formulários"
  - [ ] "Compartilhar Links"
  - [ ] "Ver Respostas"
- [ ] Animações funcionam suavemente
- [ ] Cores e gradientes corretos
- [ ] Console sem erros

### 2.2 Sidebar/Menu

- [ ] Sidebar aparece à esquerda
- [ ] Badge "Premium" no topo
- [ ] 5 itens do menu visíveis:
  - [ ] Início
  - [ ] Criar formulário
  - [ ] Ver formulários
  - [ ] Respostas (antes "Dashboard")
  - [ ] Configurações
- [ ] Hover nos itens funciona
- [ ] Navegação entre páginas funciona
- [ ] Item ativo highlighted corretamente
- [ ] Botão collapse/expand funciona

### 2.3 Criar Formulário (`/admin`)

#### Configurações Básicas
- [ ] Página carrega
- [ ] Campo "Nome do Formulário" funciona
- [ ] Campo "Descrição" funciona
- [ ] Botão "Configurações Avançadas" funciona
- [ ] Seção "Elementos do Formulário" visível
- [ ] Preview ao lado funciona

#### Elementos de Formulário
- [ ] Adicionar "Título" funciona
- [ ] Adicionar "Texto" funciona
- [ ] Adicionar "Pergunta" funciona
- [ ] Adicionar "Quebra de Página" funciona
- [ ] Deletar elemento funciona
- [ ] Editar elemento funciona

#### Drag and Drop ⭐ CRÍTICO
- [ ] Grip handle (⋮⋮) aparece ao hover
- [ ] Arrastar elemento dentro da mesma página funciona
- [ ] Elemento se move para nova posição
- [ ] Ordem salva corretamente
- [ ] Arrastar páginas (multi-page) funciona
- [ ] Páginas reordenam corretamente

#### Formatação de Texto ⭐ CRÍTICO
- [ ] Toolbar de formatação aparece
- [ ] Botão Bold (B) funciona
- [ ] Botão Italic (I) funciona
- [ ] Botão Underline (U) funciona
- [ ] Botão Strikethrough (S) funciona
- [ ] Seletor de tamanho de fonte funciona (xs → 6xl)
- [ ] Alinhamento (esquerda/centro/direita) funciona
- [ ] Preview mostra formatação em tempo real

#### Sistema de Pontuação
- [ ] Adicionar pontos a perguntas funciona
- [ ] Campo "Pontos Mínimos" funciona
- [ ] Sistema de qualificação funciona:
  - [ ] approved (>= pontos mínimos)
  - [ ] rejected (< pontos mínimos)

#### Páginas de Conclusão
- [ ] Ver páginas de conclusão funciona
- [ ] Criar página de sucesso funciona
- [ ] Criar página de falha funciona
- [ ] Personalizar mensagens funciona
- [ ] Vincular a formulário funciona

#### Templates de Design
- [ ] Ver templates funciona
- [ ] Aplicar template funciona
- [ ] Cores mudam corretamente
- [ ] Tipografia muda corretamente

#### Salvar Formulário
- [ ] Botão "Salvar Formulário" funciona
- [ ] Toast "Formulário salvo" aparece
- [ ] Formulário aparece em "Ver formulários"
- [ ] ID do formulário gerado

### 2.4 Ver Formulários (`/admin/formularios`)

- [ ] Lista de formulários carrega
- [ ] Cada card mostra:
  - [ ] Nome do formulário
  - [ ] Descrição
  - [ ] Data de criação
  - [ ] Número de respostas
  - [ ] Pontuação mínima
- [ ] Botões de ação funcionam:
  - [ ] Abrir formulário (ícone ExternalLink)
  - [ ] Copiar link (ícone Copy)
  - [ ] Editar (ícone Edit)
  - [ ] Deletar (ícone Trash)
- [ ] Copiar link funciona (toast "Link copiado!")
- [ ] Link copiado está correto: `https://.../form/{id}`
- [ ] Deletar formulário pede confirmação
- [ ] Deletar formulário remove da lista

### 2.5 Editar Formulário (`/admin/editar/:id`)

- [ ] Formulário carrega com dados existentes
- [ ] Todos os campos preenchidos
- [ ] Elementos do formulário aparecem
- [ ] Editar elementos funciona
- [ ] Salvar mudanças funciona
- [ ] Toast "Formulário atualizado" aparece

### 2.6 Formulário Público (`/form/:id`)

#### Carregamento
- [ ] Formulário público carrega
- [ ] Design aplicado (cores, fontes)
- [ ] Título e descrição aparecem
- [ ] Todos os elementos renderizados
- [ ] Formatação de texto preservada

#### Preenchimento
- [ ] Campo texto funciona
- [ ] Campo email funciona
- [ ] Campo telefone funciona
- [ ] Perguntas múltipla escolha funcionam
- [ ] Validação de campos obrigatórios funciona
- [ ] Navegação entre páginas (multi-page) funciona
- [ ] Botão "Próximo" funciona
- [ ] Botão "Anterior" funciona

#### Submissão
- [ ] Botão "Enviar" funciona
- [ ] Loading state aparece
- [ ] Dados enviados para API
- [ ] Página de conclusão correta aparece:
  - [ ] Sucesso se approved
  - [ ] Falha se rejected
- [ ] Pontuação calculada corretamente
- [ ] Submissão salva no banco

### 2.7 Respostas (`/admin/dashboard`)

- [ ] Página carrega (antes era "Dashboard")
- [ ] Título "Informações Recebidas" aparece
- [ ] Contador de respostas correto
- [ ] Cards de estatísticas aparecem:
  - [ ] Total de aprovados (verde)
  - [ ] Total de reprovados (vermelho)
- [ ] Lista de submissões aparece
- [ ] Cada submissão mostra:
  - [ ] Nome do lead
  - [ ] Email
  - [ ] Telefone
  - [ ] Data/hora
  - [ ] Status (Aprovado/Não Aprovado)
  - [ ] Pontuação
- [ ] Badge de status correto (verde/vermelho)

### 2.8 Configurações (`/configuracoes`)

- [ ] Página carrega
- [ ] Seção "Integração Supabase" aparece
- [ ] Campo "Supabase URL" funciona
- [ ] Campo "Supabase Anon Key" funciona
- [ ] Botão "Salvar Configurações" funciona
- [ ] Toast "Configurações salvas" aparece
- [ ] Configurações salvas no banco (app_settings)
- [ ] Instruções de setup visíveis

---

## 📱 FASE 3: WhatsApp Dashboard

### 3.1 Dashboard Principal (`/whatsapp`)

#### Carregamento
- [ ] Página carrega
- [ ] Header "Dashboard WhatsApp" aparece
- [ ] Subtítulo "Atendimento com IA" aparece
- [ ] Botão "WhatsApp" no header superior funciona
- [ ] Botão "Formulário" no header superior funciona

#### Sidebar de Conversas
- [ ] Lista de conversas aparece
- [ ] Barra de busca funciona
- [ ] Conversas demo aparecem (modo demo):
  - [ ] Clara luisa Costa Viana
  - [ ] Gabriel Emerick
  - [ ] Teste
  - [ ] Carlos Eduardo
  - [ ] Ana Beatriz
- [ ] Avatar/iniciais aparecem
- [ ] Última mensagem visível
- [ ] Timestamp visível
- [ ] Online status (ponto verde) aparece

#### Labels/Etiquetas ⭐ CRÍTICO
- [ ] Labels aparecem em cada conversa
- [ ] 4 labels padrão criadas:
  - [ ] "Formulário não enviado" (azul)
  - [ ] "Formulário incompleto" (laranja)
  - [ ] "Formulário aprovado" (verde)
  - [ ] "Formulário reprovado" (vermelho)
- [ ] Cor da label correta
- [ ] Botão "Etiquetas" no header funciona
- [ ] Modal de etiquetas abre
- [ ] Lista de etiquetas aparece
- [ ] Criar nova etiqueta funciona
- [ ] Editar etiqueta funciona
- [ ] Deletar etiqueta funciona
- [ ] Color picker funciona

#### Área de Chat
- [ ] Selecionar conversa abre chat
- [ ] Nome do contato aparece no topo
- [ ] Telefone aparece
- [ ] Mensagens aparecem
- [ ] Mensagens enviadas (direita, verde)
- [ ] Mensagens recebidas (esquerda, branca)
- [ ] Timestamps corretos
- [ ] Scroll funciona

#### Envio de Mensagens
- [ ] Campo de texto funciona
- [ ] Botão de envio funciona
- [ ] Mensagem aparece no chat
- [ ] Mensagem salva no "histórico"
- [ ] Botão de mídia aparece
- [ ] Enviar imagem funciona (demo)
- [ ] Enviar áudio funciona (demo)
- [ ] Enviar vídeo funciona (demo)

#### Polling/Atualização Automática ⭐ CRÍTICO
- [ ] Console mostra: "🔄 [Polling] Leads atualizados"
- [ ] Polling a cada 10 segundos
- [ ] Labels atualizam automaticamente
- [ ] Contador de leads atualiza
- [ ] Sem erros de polling no console

### 3.2 Configurações WhatsApp (`/whatsapp/settings`)

- [ ] Página carrega
- [ ] Seção "Evolution API" aparece
- [ ] Campo "API URL" funciona
- [ ] Campo "API Key" funciona
- [ ] Campo "Instance Name" funciona
- [ ] Botão "Salvar" funciona
- [ ] Toast "Configurações salvas" aparece
- [ ] Botão "Testar Conexão" funciona
- [ ] Modo demo funciona sem API configurada

---

## 🔄 FASE 4: Sincronização Supabase ↔ PostgreSQL

### 4.1 Configuração

- [ ] Supabase URL configurado (Secrets)
- [ ] Supabase Anon Key configurado (Secrets)
- [ ] Servidor detecta Supabase no startup:
  - [ ] Log: "📡 Supabase configurado via..."
  - [ ] Log: "✅ Sincronização automática concluída"

### 4.2 Sincronização Automática (Startup)

- [ ] Servidor inicia
- [ ] Sincronização roda automaticamente
- [ ] Log mostra: "X leads sincronizados"
- [ ] Leads aparecem no banco PostgreSQL
- [ ] Labels atualizam no WhatsApp

### 4.3 Sincronização Manual (API)

- [ ] Endpoint funciona:
  ```bash
  curl -X POST http://localhost:5000/api/leads/sync-from-supabase
  ```
- [ ] Resposta JSON:
  ```json
  {
    "success": true,
    "synced": X,
    "message": "..."
  }
  ```
- [ ] Leads sincronizados do Supabase
- [ ] Dados corretos no PostgreSQL

### 4.4 Integridade de Dados

- [ ] Telefone normalizado corretamente
- [ ] Nome do lead preservado
- [ ] Email preservado
- [ ] Form status correto:
  - [ ] "not_sent"
  - [ ] "incomplete"
  - [ ] "completed"
- [ ] Qualification status correto:
  - [ ] null
  - [ ] "approved"
  - [ ] "rejected"
- [ ] Timestamps corretos
- [ ] Sem duplicatas

---

## 🏗️ FASE 5: Build de Produção

### 5.1 Build Frontend

- [ ] Executar `npm run build`
- [ ] Build completa sem erros
- [ ] Tempo: ~20 segundos
- [ ] Arquivos gerados em `dist/public/`:
  - [ ] index.html
  - [ ] assets/index-*.css
  - [ ] assets/index-*.js
  - [ ] favicon.ico
  - [ ] robots.txt
- [ ] Tamanho total: ~5.1MB
- [ ] CSS: ~85KB (gzip: ~14KB)
- [ ] JS: ~943KB (gzip: ~270KB)

### 5.2 Servidor de Produção

- [ ] Executar `npm start`
- [ ] NODE_ENV=production
- [ ] Servidor inicia
- [ ] Porta 5000 ativa
- [ ] Log: "Server running on port 5000"
- [ ] Arquivos estáticos servidos de dist/public/

### 5.3 Validação em Produção

- [ ] Homepage carrega
- [ ] Todas as rotas funcionam
- [ ] Assets carregam corretamente
- [ ] API funciona
- [ ] Banco de dados conecta
- [ ] Sem erros no console
- [ ] Performance adequada

---

## 🧪 FASE 6: Testes de Integração End-to-End

### 6.1 Fluxo Completo: Criar → Compartilhar → Submeter

1. **Criar Formulário**
   - [ ] Acessar `/admin`
   - [ ] Criar formulário "Teste E2E"
   - [ ] Adicionar campos: Nome, Email, Telefone
   - [ ] Adicionar perguntas com pontuação
   - [ ] Definir pontos mínimos: 50
   - [ ] Salvar formulário

2. **Compartilhar Link**
   - [ ] Acessar `/admin/formularios`
   - [ ] Copiar link do formulário
   - [ ] Link no formato correto

3. **Submeter Formulário (Aprovado)**
   - [ ] Abrir link em aba anônima
   - [ ] Preencher todos os campos
   - [ ] Escolher respostas com pontuação >= 50
   - [ ] Submeter formulário
   - [ ] Página de sucesso aparece
   - [ ] Badge "Aprovado" aparece

4. **Verificar Resposta**
   - [ ] Acessar `/admin/dashboard` (Respostas)
   - [ ] Submissão aparece
   - [ ] Status "Aprovado" (verde)
   - [ ] Pontuação >= 50
   - [ ] Dados corretos

5. **Verificar WhatsApp (se telefone fornecido)**
   - [ ] Acessar `/whatsapp`
   - [ ] Lead aparece (após sincronização)
   - [ ] Label "Formulário aprovado" (verde)
   - [ ] Nome correto

### 6.2 Fluxo Completo: Formulário Reprovado

1. **Submeter com pontuação baixa**
   - [ ] Abrir formulário
   - [ ] Escolher respostas com pontuação < 50
   - [ ] Submeter
   - [ ] Página de falha aparece
   - [ ] Badge "Não Aprovado"

2. **Verificar**
   - [ ] Respostas: Status "Não Aprovado" (vermelho)
   - [ ] WhatsApp: Label "Formulário reprovado" (vermelho)

### 6.3 Fluxo Completo: Edição de Formulário

1. **Editar formulário existente**
   - [ ] Acessar `/admin/formularios`
   - [ ] Clicar em "Editar"
   - [ ] Modificar campos
   - [ ] Adicionar/remover elementos
   - [ ] Salvar mudanças

2. **Verificar**
   - [ ] Mudanças salvas
   - [ ] Formulário público reflete mudanças
   - [ ] Submissões antigas preservadas

---

## 🚨 FASE 7: Tratamento de Erros

### 7.1 Erros de Banco de Dados

- [ ] Simular DATABASE_URL inválido
- [ ] Erro tratado graciosamente
- [ ] Mensagem de erro clara
- [ ] Servidor não crasha

### 7.2 Erros de API

- [ ] Enviar dados inválidos para API
- [ ] Resposta com status 400/422
- [ ] Mensagem de erro JSON
- [ ] Frontend mostra toast de erro

### 7.3 Erros de Supabase

- [ ] Supabase URL inválido
- [ ] Log mostra erro
- [ ] Sincronização falha graciosamente
- [ ] Aplicação continua funcionando

### 7.4 Erros de Evolution API

- [ ] Evolution API não configurado
- [ ] Modo demo funciona
- [ ] Mensagem informativa aparece
- [ ] WhatsApp dashboard funciona (demo)

---

## 📊 FASE 8: Performance e Otimização

### 8.1 Tempos de Carregamento

- [ ] Homepage: < 2s
- [ ] Criar formulário: < 1s
- [ ] Ver formulários: < 2s
- [ ] Respostas: < 2s
- [ ] WhatsApp dashboard: < 2s
- [ ] Formulário público: < 1.5s

### 8.2 Uso de Recursos

- [ ] Memória do servidor: razoável
- [ ] CPU: < 50% em uso normal
- [ ] Banco de dados: queries otimizadas
- [ ] Sem memory leaks
- [ ] Polling não sobrecarrega

### 8.3 Assets

- [ ] Imagens otimizadas
- [ ] CSS minificado (produção)
- [ ] JS minificado (produção)
- [ ] Gzip ativado
- [ ] Fonts carregam corretamente

---

## 🔐 FASE 9: Segurança

### 9.1 Secrets

- [ ] DATABASE_URL não exposto no código
- [ ] SUPABASE_ANON_KEY não exposto
- [ ] Secrets no Replit Secrets (Tools → Secrets)
- [ ] .gitignore configurado corretamente

### 9.2 Validação de Inputs

- [ ] Campos obrigatórios validados
- [ ] Email validado
- [ ] Telefone validado
- [ ] SQL injection prevenido (Drizzle ORM)
- [ ] XSS prevenido

### 9.3 API

- [ ] Endpoints protegidos quando necessário
- [ ] Rate limiting (se configurado)
- [ ] CORS configurado
- [ ] Headers de segurança

---

## ✨ FASE 10: Experiência do Usuário

### 10.1 Design

- [ ] Cores consistentes
- [ ] Tipografia legível
- [ ] Espaçamento adequado
- [ ] Responsivo (mobile/desktop)
- [ ] Animações suaves
- [ ] Ícones claros

### 10.2 Feedback ao Usuário

- [ ] Toasts aparecem em ações
- [ ] Loading states visíveis
- [ ] Mensagens de erro claras
- [ ] Confirmações de ações
- [ ] Badges informativos

### 10.3 Navegação

- [ ] Sidebar fácil de usar
- [ ] Breadcrumbs (se aplicável)
- [ ] Botões de voltar funcionam
- [ ] Links externos abrem nova aba
- [ ] Rotas corretas

---

## 📝 FASE 11: Documentação

- [ ] README.md atualizado
- [ ] GUIA_EXPORTACAO_COMPLETO.md criado
- [ ] SETUP_INICIAL.md acessível
- [ ] replit.md atualizado
- [ ] Todos os guias no repositório
- [ ] Instruções claras
- [ ] Exemplos de código
- [ ] Troubleshooting completo

---

## ✅ RESUMO FINAL

### Estatísticas de Validação

- **Total de Itens:** ~250 checks
- **Fases:** 11 fases
- **Tempo Estimado:** 45-60 minutos para validação completa
- **Criticidade:** 
  - 🔴 Crítico: ~80 itens
  - 🟡 Importante: ~100 itens
  - 🟢 Opcional: ~70 itens

### Critérios de Aprovação

Para considerar a plataforma **100% pronta para exportação**, você deve ter:

- ✅ **Mínimo 95%** dos itens críticos (🔴) passando
- ✅ **Mínimo 90%** dos itens importantes (🟡) passando
- ✅ **Mínimo 80%** dos itens opcionais (🟢) passando
- ✅ **Zero** erros bloqueantes
- ✅ Build de produção funcionando
- ✅ Documentação completa

---

**Última Atualização:** 28 de outubro de 2025  
**Validado por:** Replit Agent  
**Status:** ✅ Pronto para uso
