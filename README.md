# DermaDose — Memoria LaTeX

Memoria científica y técnica del proyecto DermaDose. La carpeta `DermaDose_Memoria/` contiene las fuentes LaTeX, capítulos, bibliografía, figuras, scripts y datos auxiliares necesarios para continuar la edición y compilación.

Edición de 28 de noviembre de 2026, que describe DermaDose 0.8.0. Para compilar, desde `DermaDose_Memoria/`:

    latexmk -pdf -interaction=nonstopmode -halt-on-error memoria.tex

Los ficheros auxiliares de LaTeX no se guardan en el repositorio; `memoria.pdf` contiene la versión compilada.
