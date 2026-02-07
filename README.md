# Documentación de la API de YOM

Este repositorio contiene la documentación de la API de YOM, diseñada para ser publicada en GitHub Pages.

## Estructura del Proyecto

```
docs/
├── _config.yml           # Configuración de GitHub Pages
├── api/                  # Documentación de endpoints
│   ├── supervisores.md  # Documentación del endpoint de Supervisores
│   └── ...             # Otros endpoints
└── README.md           # Este archivo
```

## Desarrollo Local

Para ejecutar la documentación localmente:

1. Instalar Ruby y Bundler
2. Ejecutar `bundle install`
3. Ejecutar `bundle exec jekyll serve`
4. Visitar `http://localhost:4000`

## Despliegue

La documentación se despliega automáticamente en GitHub Pages cuando se hace push a la rama `main`.

## Contribución

1. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
2. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
3. Push a la rama (`git push origin feature/AmazingFeature`)
4. Abrir un Pull Request 