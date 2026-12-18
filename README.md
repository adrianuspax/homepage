# Homepage

Página inicial pessoal em Jekyll (`jekyll-theme-hacker`) hospedada via GitHub Pages.

## Como expandir

### Buscadores (barra de pesquisa no topo)
Os motores de busca ficam em [`_data/buscadores.yml`](_data/buscadores.yml). Para adicionar novos sites de busca:

```yaml
- name: Meu Buscador
  url: https://exemplo.com/search?q=
  default: true        # opcional (define como padrão)
```

*(Se o termo de busca precisar ficar no meio da URL, use `{q}` no local desejado, ex.: `https://exemplo.com/busca/{q}/itens`.)*

### Inteligências Artificiais (barra de perguntas no topo)
As opções de IA ficam em [`_data/ias.yml`](_data/ias.yml). Para adicionar novas IAs:

```yaml
- name: Minha IA
  url: https://exemplo.ai/?q=
  default: true        # opcional (define como padrão)
  copy_prompt: true    # opcional (copia a pergunta e abre a URL, útil p/ sites que não aceitam ?q=)
```

### Tradutor Híbrido (EN ↔ PT)
Os serviços externos da barra de tradução ficam em [`_data/tradutores.yml`](_data/tradutores.yml):

```yaml
- name: Meu Tradutor
  en_to_pt: https://exemplo.com/en-pt?text={q}
  pt_to_en: https://exemplo.com/pt-en?text={q}
  default: true        # opcional (define como padrão)
```

### Mais acessados (somente ícone)
Os botões de acesso rápido no topo ficam em [`_data/mais_acessados.yml`](_data/mais_acessados.yml):

```yaml
- name: Meu Site
  url: https://exemplo.com/
  icon: meu-site.svg   # opcional (usa assets/icons/link.svg se omitido)
  new_tab: false       # opcional (por padrão abre em nova aba)
```

### Categorias e links
Toda a lista de categorias e links fica centralizada em [`_data/links.yml`](_data/links.yml). Para adicionar novas categorias ou sites, basta editar esse arquivo:

```yaml
- category: Nova Categoria
  items:
    - name: Meu Site
      url: https://exemplo.com/
      icon: meu-site.svg   # opcional (usa assets/icons/link.svg se omitido)
      new_tab: false       # opcional (por padrão abre em nova aba)
```

### Ícones
- Os ícones ficam salvos localmente em `assets/icons/` (formato `.svg`).
- Caso não especifique `icon`, o template usa automaticamente `assets/icons/link.svg`.

### Outros (rodapé recolhível, apenas texto)
Links menos relevantes no rodapé ficam em [`_data/outros.yml`](_data/outros.yml), sem categorias e sem ícones:

```yaml
- name: Meu Link
  url: https://exemplo.com/
  new_tab: false       # opcional (por padrão abre em nova aba)
```

## Ferramentas e atalhos
- **Abas rápidas no topo**: alterne entre **Busca** (`Alt+1`), **IA** (`Alt+2`) e **Tradutor** (`Alt+3`).
- **Filtro instantâneo**: pressione `/` para focar o filtro, digite parte do nome/categoria e pressione `Enter` para abrir imediatamente o primeiro link destacado (`Esc` limpa o filtro).
- **Categorias recolhíveis**: clique no título de qualquer categoria para recolher ou expandir; o navegador memoriza sua preferência no `localStorage`.
- **Teclado Alfanumérico (`123 / ABC` ou `Alt+K`)**: abre um teclado padrão de smartphone (`2=ABC` até `9=WXYZ`) para digitar/converter sequências numéricas e copiá-las com `Enter` (o campo é limpo automaticamente ao fechar).
- **Web App (PWA)**: inclui [`manifest.json`](manifest.json) para instalar a homepage na tela inicial do smartphone em modo tela cheia.
