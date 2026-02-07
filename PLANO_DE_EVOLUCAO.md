# Plano de Evolução: Ocorrências Master App (De TCC para Produto SaaS)

## 1. 📊 Análise de Mercado e Precificação

Para transformar este projeto universitário em um produto comercial (B2B), a precificação deve considerar o valor entregue (produtividade e padronização com IA).

### Modelos de Precificação Sugeridos:
1.  **Por Posto de Trabalho (Recomendado):**
    *   **R$ 199,00 / mês por posto.**
    *   *Público:* Pequenas/Médias empresas de segurança e Condomínios.
    *   *Valor:* Substitui livros físicos e padroniza relatórios.
2.  **Por Usuário (Licença):**
    *   **R$ 29,90 - R$ 49,90 / mês.**
    *   *Público:* Empresas com equipe própria.
3.  **Enterprise (Grandes Redes):**
    *   **R$ 2.000+ / mês + Setup.**
    *   *Necessário:* Painel administrativo robusto e SLA garantido.

**Diferencial Competitivo:** A funcionalidade de "Limpar Relatório com IA" é o maior argumento de venda, reduzindo riscos jurídicos de relatórios mal escritos.

---

## 2. 🛠️ Análise Técnica e Pontos de Melhoria

Para suportar uma operação comercial, o sistema precisa evoluir em três pilares: **Estabilidade**, **Segurança** e **Manutenção**.

### Pontos Críticos Identificados:
1.  **🚨 Sessão Volátil (Crítico):**
    *   *Problema:* O token JWT fica apenas na memória. Um "refresh" na página desloga o usuário.
    *   *Risco:* Perda de dados durante rondas se o navegador recarregar.
    *   *Solução:* Persistência segura (`localStorage` ou Cookies) e Refresh Token.
2.  **🎨 Estilos Inline:**
    *   *Problema:* Uso excessivo de `style={{ ... }}` dificulta manutenção e temas.
    *   *Solução:* Adotar CSS Modules, Styled Components ou Tailwind.
3.  **🧪 Falta de Testes:**
    *   *Problema:* Risco alto de bugs em atualizações ("regressão").
    *   *Solução:* Testes E2E (Cypress/Playwright) para fluxos críticos (Login, Relatório).
4.  **📱 Experiência Offline:**
    *   *Status:* Service Worker já implementado (ótimo!).
    *   *Melhoria:* Adicionar indicador visual de "Sem Conexão".

---

## 3. 🚀 Plano de Ação Imediato (MVP 2.0)

A prioridade é garantir que o produto seja usável no dia-a-dia sem frustrações.

### Fase 1: Estabilidade (Urgente)
- [ ] **Implementar Persistência de Sessão:**
    - Salvar token no login.
    - Recuperar token ao abrir o app.
    - Gerenciar logout corretamente.
- [ ] **Feedback de Conectividade:**
    - Avisar usuário quando estiver offline.

### Fase 2: Manutenção e Escala
- [ ] **Refatoração de CSS:** Criar design system básico.
- [ ] **Testes Automatizados:** Cobrir fluxo de Login e Envio de Relatório.

---

## 4. 📝 Detalhamento Técnico: Persistência de Sessão

### Alterações Necessárias:

#### 1. Autenticação (Login.tsx)
- Ao receber o token da API, salvar em `localStorage.setItem('authToken', token)`.

#### 2. Inicialização (App.tsx)
- Ao carregar o app (`useEffect`), verificar:
  ```javascript
  const token = localStorage.getItem('authToken');
  if (token) setToken(token);
  ```

#### 3. Logout (Layout.tsx)
- Ao clicar em sair:
  ```javascript
  localStorage.removeItem('authToken');
  setToken(null);
  ```

### Validação
1.  Fazer login e recarregar a página (F5) -> Deve permanecer logado.
2.  Fechar e abrir o navegador -> Deve permanecer logado.
3.  Fazer logout -> Deve limpar o storage e voltar para login.
