# GranjaControl 🥚
### Sistema de Gestão de Produção de Ovos — com Supabase (PostgreSQL)

---

## 📁 Estrutura dos Arquivos

```
granja/
├── index.html          ← Interface principal (HTML)
├── granja.css          ← Estilos visuais (CSS)
├── granja.js           ← Lógica da aplicação (JavaScript)
├── supabase.config.js  ← ⚠️  Suas credenciais do banco (configurar aqui)
└── banco.sql           ← Script SQL para criar as tabelas
```

---

## 🚀 Configuração Passo a Passo

### 1. Criar conta no Supabase (gratuito)
1. Acesse **https://supabase.com** e clique em **Start your project**
2. Crie uma conta (GitHub ou e-mail)
3. Clique em **New project**
4. Escolha um nome (ex: `granja-demo`) e uma senha para o banco
5. Aguarde ~2 minutos até o projeto ficar pronto

---

### 2. Criar as tabelas no banco
1. No painel do Supabase, vá em **SQL Editor** (menu lateral)
2. Clique em **+ New query**
3. Abra o arquivo `banco.sql` deste projeto
4. Copie todo o conteúdo e cole no editor
5. Clique em **Run** (▶)
6. Deve aparecer "Success" em verde ✅

---

### 3. Copiar as credenciais
1. No painel do Supabase, vá em **Project Settings** → **API**
2. Copie os dois valores:
   - **Project URL** → algo como `https://xyzabc.supabase.co`       
   https://ungfgdzwtjjmcumbqbpp.supabase.co       
   
   - **anon public** key → uma string longa começando com `eyJ...`       eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InVuZ2ZnZHp3dGpqbWN1bWJxYnBwIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzMyOTY2NzQsImV4cCI6MjA4ODg3MjY3NH0.Fm86uyrsD0hNKlnPs8Sa6rWFsEuWuRPnBBROuS-5Qfc



---

### 4. Configurar o arquivo `supabase.config.js`
Abra o arquivo `supabase.config.js` e substitua os valores:

```js
const SUPABASE_URL  = 'https://ungfgdzwtjjmcumbqbpp.supabase.co';   // ← substitua
const SUPABASE_KEY  = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InVuZ2ZnZHp3dGpqbWN1bWJxYnBwIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzMyOTY2NzQsImV4cCI6MjA4ODg3MjY3NH0.Fm86uyrsD0hNKlnPs8Sa6rWFsEuWuRPnBBROuS-5Qfc';                  // ← substitua

```

Salve o arquivo.

---

### 5. Abrir o sistema
> ⚠️ **Importante:** por usar `import` (ES Modules), o sistema **não funciona
> abrindo o arquivo diretamente no navegador** (`file://`).
> É necessário servir com um servidor HTTP local.

**Opção A — VS Code (recomendado):**
1. Instale a extensão **Live Server** (ritwickdey.LiveServer)
2. Clique com botão direito em `index.html` → **Open with Live Server**

**Opção B — Python (qualquer sistema):**
```bash
# Navegue até a pasta do projeto
cd caminho/para/granja

# Python 3
python -m http.server 8080

# Acesse no navegador:
# http://localhost:8080
```

**Opção C — Node.js:**
```bash
npx serve .
```

---

## 🗄️ Estrutura do Banco de Dados

| Tabela     | Descrição                              |
|------------|----------------------------------------|
| `lotes`    | Cadastro dos lotes de galinhas         |
| `producao` | Registro diário de ovos coletados      |
| `saidas`   | Saídas do estoque (vendas/perdas)      |
| `despesas` | Custos operacionais da granja          |

---

## 🔧 Módulos do Sistema

| Módulo       | Funcionalidade                                    |
|--------------|---------------------------------------------------|
| 🏠 Início    | Dashboard com KPIs, gráfico e resumo geral        |
| 🥚 Produção  | Registro e histórico de coleta por lote e data    |
| 💰 Despesas  | Controle de custos com cálculo de custo/ovo       |
| 📦 Estoque   | Entradas automáticas + saídas manuais + saldo     |
| 📈 Relatórios| Melhor dia, médias e gráfico histórico            |
| 🐔 Lotes     | Cadastro e gestão dos lotes de galinhas           |

---

## ❓ Problemas Comuns

**"Erro ao conectar com o banco"**
→ Verifique se `SUPABASE_URL` e `SUPABASE_KEY` estão corretos em `supabase.config.js`

**Tela em branco ou erros no console**
→ Certifique-se de estar usando um servidor HTTP local (não abrir como `file://`)

**"permission denied" no Supabase**
→ Execute novamente o script `banco.sql` para garantir que as policies RLS foram criadas

---

*GranjaControl v2.0 — desenvolvido com JavaScript puro + Supabase*
