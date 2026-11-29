# Hoja de ejercicios 3 – Bioinformática en laboratorio (GBIO)

Cuaderno `main.ipynb` con la resolución de los cuatro ejercicios de la hoja 3, basados en BLAST:

1. **Alerta epidemiológica:** identificación de una bacteria a partir de una secuencia 16S de LCR (`blastn`, local y online).
2. **La caza de enzimas industriales:** traducción en los 6 marcos de lectura e identificación de la proteína (`blastx`).
3. **Proteínas célebres contra el genoma humano:** una sola ejecución de `tblastn` local con tres proteínas (mioglobina, albúmina y preproglucagón) contra GRCh38.
4. **El árbol de la vida:** `blastp` de la hemoglobina α humana contra `nr` y comentario de los 10 mejores hits.

El cuaderno **no se conecta a NCBI** y **no guarda XML de resultados**: cada vez que se ejecuta carga las secuencias y hace el análisis. El BLAST local se ejecuta con BLAST+, y los resultados del BLAST online (ejercicios 1, 2 y 4) se leen de los XML ya descargados desde la web de NCBI.

## Requisitos

- **Python 3.11** con las dependencias de `requirements.txt` (`pip install -r requirements.txt`). La principal es Biopython.
- **NCBI BLAST+** instalado y en el `PATH` (`blastn`, `tblastn` y `makeblastdb`). No se instala con pip: se descarga desde NCBI. Para comprobarlo: `blastn -version`.
- Espacio libre en disco para la base de datos del genoma (varios GB) y unos minutos en la primera ejecución.

## Estructura del proyecto

| Archivo | Para qué sirve |
|---|---|
| `main.ipynb` | Cuaderno con los cuatro ejercicios |
| `blastdb/16S_ribosomal_RNA.tar.gz` | Base de datos 16S para el BLAST local del ejercicio 1. El cuaderno la extrae en la misma carpeta si hace falta |
| `genoma_humano/GRCh38.fna.gz` | Genoma humano (**no está en el repositorio**, ver más abajo) |
| `GN93KTEF016-Alignment.xml` | Ejercicio 1: resultado del `blastn` online (web de NCBI) |
| `blastx_geiser.xml` | Ejercicio 2: resultado del `blastx` online |
| `hba_blastp_nr.xml` | Ejercicio 4: resultado del `blastp` online contra `nr` |
| `P02144.fasta`, `P02768.fasta`, `P01275.fasta` | Ejercicio 3: mioglobina, albúmina y preproglucagón (UniProt) |
| `P69905.fasta` | Ejercicio 4: hemoglobina α humana (UniProt) |

## Descargar el genoma humano (necesario para el ejercicio 3)

El genoma pesa ~1 GB y no está en el repositorio. Descárgalo a mano (con el navegador) y guárdalo como `genoma_humano/GRCh38.fna.gz`:

```
https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.fna.gz
```

Si la descarga se corta, el archivo queda incompleto y el cuaderno falla con `EOFError: Compressed file ended before the end-of-stream marker`. Vuelve a descargarlo.

## Cómo ejecutarlo

1. Instala los requisitos y coloca el genoma en `genoma_humano/`.
2. Abre `main.ipynb`, reinicia el kernel y elige **Run all**.
3. **Primera ejecución:** el ejercicio 3 descomprime el genoma y crea la base de datos BLAST (`GRCh38.*`) en `genoma_humano/` con `makeblastdb`, lo que tarda. El `.fna` temporal se borra al terminar. Después solo se ejecuta `tblastn`.

## Notas

- El ejercicio 1 está hecho **online y local**, como pide el enunciado. La parte online se hizo desde la web de NCBI y se leyó su XML con `NCBIXML`, porque `qblast` quedaba más de una hora en la cola del servidor.
- En el ejercicio 2, con solo 23 aa los hits de `blastx` empatan, y el cuaderno señala los de *Thermus* o Taq.
- Si BLAST+ da un error `LMDB runtime error: mdb_env_open` en Windows, puede deberse a que la ruta del proyecto tiene tildes o `ñ`. En ese caso, mueve el proyecto a una ruta sin caracteres especiales (por ejemplo, `C:\gbio`).