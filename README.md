# Estilos para Inputs e Formulários

Este projeto fornece uma folha de estilos CSS completa e responsiva para a estilização de formulários HTML. O objetivo é oferecer uma interface limpa, moderna e amigável para o usuário preencher dados.

## 🎨 Funcionalidades

- **Layout Responsivo**: Ajustes automáticos para dispositivos móveis (telas menores que 600px), transformando botões em blocos de largura total e ajustando margens.
- **Tipografia Limpa**: Utiliza a fonte Helvetica para garantir legibilidade.
- **Suporte Abrangente a Inputs**: Estilização padronizada para diversos tipos de entrada, incluindo:
  - Texto, Email, Senha, URL
  - Números, Telefone
  - Data, Hora, Seleção de Cor
  - Textareas e Selects
- **Botões Personalizados**: Estilos distintos e coloridos para botões de "Enviar" (Verde) e "Limpar" (Vermelho), com efeitos de _hover_.
- **Organização Visual**: Uso de `fieldset` e `legend` estilizados para agrupar informações logicamente.

## 🚀 Como Usar

1.  Certifique-se de que o arquivo `style.css` está na pasta do seu projeto.
2.  Link o arquivo CSS no cabeçalho (`<head>`) do seu arquivo HTML:

```html
<link rel="stylesheet" href="style.css" />
```

3.  Crie seu formulário HTML. As classes e tags serão estilizadas automaticamente. Exemplo de estrutura suportada:

```html
<form>
  <h1>Título do Formulário</h1>
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome" />

  <div class="submit-buttons">
    <button type="submit">Enviar</button>
    <button type="reset">Limpar</button>
  </div>
</form>
```
