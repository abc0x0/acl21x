# Explorador de autómatas celulares elementales 1D

Aplicación web autocontenida, optimizada para celular.

## Uso

1. Abre `index.html` en un navegador moderno.
2. Escribe una regla Wolfram entre 0 y 255, o toca los ocho resultados de la tabla local.
3. Toca o arrastra sobre la configuración actual para editar células.
4. Usa ▶ para evolucionar, `+1` para avanzar una generación, o genera una semilla central / configuración al azar.
5. Los colores de los estados 0 y 1 se pueden cambiar.

## Modelo

- Autómata celular binario.
- Vecindad simétrica de radio 1: `(x[i-1], x[i], x[i+1])`.
- Convención de Wolfram: `111, 110, 101, 100, 011, 010, 001, 000`.
- Frontera periódica (la línea se trata como un anillo).
- El número de células es adaptativo al ancho de pantalla; en un celular típico queda alrededor de 90.

No usa bibliotecas externas: solo HTML, CSS y JavaScript.
