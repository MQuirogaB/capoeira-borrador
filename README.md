# Capoeira Luanda Santiago

Web do grupo de capoeira de Santiago de Compostela. Feita con [Hugo](https://gohugo.io), publicada con GitHub Pages e monitorizada con Umami.

## Editar contido

| Que | Onde |
|---|---|
| Datos do grupo (nome, email, redes, enderezo, mapa) | `hugo.toml` → `[params]` |
| Horarios | `data/horarios.yaml` |
| Textos das páxinas | `content/*.gl.md` (galego) e `content/*.es.md` (castelán) |
| Novo evento | Crear `content/eventos/nome.gl.md` e `nome.es.md` co mesmo nome |
| Fotos | Subir a `static/images/` e listalas en `content/galeria.*.md` |
| Umami | `hugo.toml` → `[params.umami] websiteId` |

Cada `push` a `main` publica a web automaticamente (GitHub Actions).

## En local

```bash
hugo server
```
