# 🎨 Guia de Teste - Sistema de Logo e Extração de Cores

## ✅ Funcionalidades Implementadas

### 1. **Controle de Tamanho da Logo**
- Slider para ajustar tamanho de 32px até 200px
- Visualização em tempo real do tamanho atual
- Tamanho padrão: 64px

### 2. **Extração Automática de Cores**
- Ao fazer upload da logo, o sistema automaticamente extrai as cores dominantes
- Filtra cores muito claras, muito escuras ou acinzentadas
- Identifica até 5 cores vibrantes e distintas

### 3. **Sugestões de Paleta de Cores**
- Gera automaticamente 6 variações de paleta baseadas nas cores extraídas
- Cada variação mostra preview das 4 cores (Primária, Secundária, Fundo, Texto)
- Um clique aplica a paleta instantaneamente

### 4. **Preservação de Cores Originais**
- Logo é renderizada com cores originais (sem filtros CSS)
- Usa `object-contain` para manter proporções

---

## 🧪 Roteiro de Testes

### Teste 1: Upload de Logo e Extração de Cores

**Passos:**
1. Acesse `/admin` (Criar formulário)
2. Role até a seção "Personalização Visual"
3. Clique em "Fazer Upload da Logo"
4. Selecione uma imagem com cores vibrantes (ex: logo com azul, verde, vermelho)

**Resultados Esperados:**
- ✅ Toast de sucesso: "Logo enviada com sucesso. Extraindo cores..."
- ✅ Indicador de loading: "Extraindo cores da logo..." (com ícone animado)
- ✅ Toast de confirmação: "X cores encontradas na logo. Veja as sugestões abaixo."
- ✅ Seção "Cores Extraídas da Logo" aparece mostrando os círculos coloridos
- ✅ Seção "Sugestões de Paleta" aparece com 6 botões de variação

---

### Teste 2: Controle de Tamanho da Logo

**Passos:**
1. Com a logo já carregada, localize o "Tamanho da Logo"
2. Mova o slider para a esquerda (menor)
3. Mova o slider para a direita (maior)
4. Observe tanto a logo no customizador quanto no preview à direita

**Resultados Esperados:**
- ✅ Valor em px atualiza conforme você move o slider (ex: "96px", "128px")
- ✅ Logo redimensiona instantaneamente no customizador
- ✅ Logo redimensiona instantaneamente no preview em tempo real
- ✅ Proporções da logo são mantidas (não distorce)
- ✅ Alinhamento da logo é respeitado (esquerda/centro/direita)

---

### Teste 3: Aplicar Variações de Paleta

**Passos:**
1. Com cores extraídas, clique em "Variação 1"
2. Observe as cores do formulário mudarem
3. Clique em "Variação 2"
4. Repita para todas as 6 variações

**Resultados Esperados:**
- ✅ Toast de confirmação: "Variação X aplicada com sucesso"
- ✅ Cores Primária, Secundária, Fundo e Texto mudam instantaneamente
- ✅ Preview do formulário reflete as novas cores imediatamente
- ✅ Cada variação usa combinações diferentes das cores extraídas
- ✅ Contraste entre texto e fundo é mantido (legível)

---

### Teste 4: Visualização de Cores Extraídas

**Passos:**
1. Após extração, observe a seção "Cores Extraídas da Logo"
2. Passe o mouse sobre cada círculo colorido

**Resultados Esperados:**
- ✅ Mostra de 3 a 5 cores diferentes
- ✅ Cores são vibrantes (não cinza/branco/preto)
- ✅ Ao passar o mouse, mostra o código HSL da cor (ex: "hsl(210, 80%, 50%)")
- ✅ Cores são visivelmente diferentes entre si

---

### Teste 5: Preview em Tempo Real

**Passos:**
1. Altere o tamanho da logo
2. Altere o alinhamento da logo
3. Aplique diferentes variações de paleta
4. Observe o painel "Pré-visualização em Tempo Real" à direita

**Resultados Esperados:**
- ✅ Logo aparece com o tamanho escolhido
- ✅ Logo aparece alinhada corretamente (esquerda/centro/direita)
- ✅ Cores da paleta aplicada aparecem no formulário de exemplo
- ✅ Todas as mudanças são instantâneas (sem delay)

---

### Teste 6: Remoção de Logo

**Passos:**
1. Com logo carregada, clique no botão X (remover)
2. Observe o que acontece

**Resultados Esperados:**
- ✅ Logo desaparece
- ✅ Seção "Cores Extraídas da Logo" desaparece
- ✅ Seção "Sugestões de Paleta" desaparece
- ✅ Botão "Fazer Upload da Logo" reaparece
- ✅ Slider de tamanho desaparece

---

### Teste 7: Formulário Público

**Passos:**
1. Salve o formulário com logo customizada e tamanho específico
2. Copie o link público do formulário
3. Abra o link em uma nova aba (modo incógnito/anônimo)

**Resultados Esperados:**
- ✅ Logo aparece com o tamanho correto escolhido
- ✅ Logo aparece com cores originais (sem filtros)
- ✅ Alinhamento da logo está correto
- ✅ Paleta de cores escolhida está aplicada no formulário

---

### Teste 8: Diferentes Tipos de Logo

**Teste com logos variadas:**

**Logo 1: Colorida (ex: logo com azul, verde, amarelo)**
- ✅ Extrai múltiplas cores vibrantes
- ✅ Gera variações interessantes

**Logo 2: Predominantemente monocromática (ex: logo azul e branco)**
- ✅ Extrai a cor principal (azul)
- ✅ Gera variações com tons diferentes da mesma cor

**Logo 3: Logo escura em fundo transparente**
- ✅ Logo mantém transparência
- ✅ Extrai cores principais ignorando o fundo

**Logo 4: Logo clara em fundo transparente**
- ✅ Logo mantém transparência
- ✅ Extrai cores principais

---

## 🐛 Verificações de Qualidade

### Cores
- [ ] Cores extraídas são diferentes das cores padrão do sistema
- [ ] Não extrai cores muito claras (quase branco)
- [ ] Não extrai cores muito escuras (quase preto)
- [ ] Não extrai cores acinzentadas
- [ ] Cada cor extraída é visivelmente diferente das outras

### Tamanho
- [ ] Tamanho mínimo (32px) não deixa a logo muito pequena/ilegível
- [ ] Tamanho máximo (200px) não quebra o layout
- [ ] Slider funciona suavemente sem saltos
- [ ] Valor exibido corresponde ao tamanho real

### Paleta
- [ ] Todas as 6 variações são diferentes entre si
- [ ] Variações são visualmente agradáveis
- [ ] Texto é legível em todas as variações (contraste adequado)
- [ ] Aplicar variação não quebra outros elementos do formulário

### Performance
- [ ] Upload de logo é rápido (< 3 segundos para imagens normais)
- [ ] Extração de cores é rápida (< 2 segundos)
- [ ] Aplicar variação é instantâneo (< 100ms)
- [ ] Preview atualiza em tempo real sem lag

---

## 🔍 Casos Extremos a Testar

### 1. Logo muito grande (> 5MB)
- Sistema deve lidar graciosamente

### 2. Formato de imagem incomum (.webp, .svg)
- Deve aceitar ou dar mensagem clara de erro

### 3. Logo completamente preta ou branca
- Deve avisar que não conseguiu extrair cores

### 4. Logo com gradiente complexo
- Deve extrair as cores principais do gradiente

---

## ✅ Checklist Final

Antes de considerar o teste completo, verifique:

- [ ] Upload funciona com diferentes tipos de imagem
- [ ] Slider de tamanho funciona perfeitamente
- [ ] Cores extraídas fazem sentido visualmente
- [ ] 6 variações de paleta aparecem
- [ ] Clicar em variação aplica as cores
- [ ] Preview em tempo real funciona
- [ ] Logo aparece correta no formulário público
- [ ] Remover logo limpa tudo corretamente
- [ ] Todas as mensagens de feedback aparecem (toasts)
- [ ] Não há erros no console do navegador

---

## 📝 Reportar Problemas

Se encontrar algum problema, anote:
1. **O que você fez** (passos para reproduzir)
2. **O que esperava acontecer**
3. **O que realmente aconteceu**
4. **Mensagens de erro** (se houver)
5. **Screenshot** do problema

---

## 🎯 Funcionalidades Especiais

### Sistema tipo Canva
- ✨ Extração automática de cores da logo (igual ao Canva)
- ✨ Sugestões inteligentes de paleta
- ✨ Um clique para aplicar variações
- ✨ Feedback visual em todas as etapas

### Preservação de Qualidade
- ✨ Logo mantém cores originais (sem filtros CSS)
- ✨ Preserva transparência
- ✨ Mantém proporções

---

## 🚀 Pronto para Produção

Após completar todos os testes acima, o sistema está pronto para uso em produção!

**Última atualização:** 28 de outubro de 2025
