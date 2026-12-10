# Homepage

Página inicial pessoal em Jekyll (`jekyll-theme-hacker`) hospedada via GitHub Pages.

## Como expandir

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
