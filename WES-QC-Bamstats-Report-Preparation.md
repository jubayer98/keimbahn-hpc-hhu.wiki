# WES QC/Bamstats Report Preparation (HPC @ HHU)

This guide documents the workflow for preparing **Whole Exome Sequencing (WES)** data and generating **QC/Bamstats reports** on the **HPC cluster of HHU**.

The process involves:

1. Checking for BAM file availability.
2. Copying BAM and BAI files into a run-specific directory.
3. Verifying file counts.
4. Running **Qualimap** for QC reports.
5. Fixing problematic BAM files (if needed).
6. Collecting final PDF reports.
7. (Optional) Cleaning up temporary files.

---

## 1. Verify BAM Files Exist for the Run

Assume your user directory is `user98`, and BAM files are stored in:

```bash
/gpfs/user98/bamFiles
```

Move into that directory and check whether the expected BAM files are present:

```bash
samples="sample1 sample2 sample3"

# Check which BAM files are available
for s in $samples; do
    if find . -type f -name "$s.bam" -print -quit | grep -q .; then
        echo "Available: $s.bam"
    fi
done

# Check which BAM files are missing
for s in $samples; do
    if ! find . -type f -name "$s.bam" -print -quit | grep -q .; then
        echo "Missing: $s.bam"
    fi
done
```

---

## 2. Copy BAM and BAI Files to Run Directory

If all BAM files are present, copy them (along with their `.bai` index files) into a run-specific directory (e.g., `RUN_ID`):

```bash
samples="sample1 sample2 sample3"
mkdir -p RUN_ID

for s in $samples; do
    f=$(find . -type f -name "$s.bam" -print -quit)
    if [[ -n "$f" ]]; then
        cp "$f" RUN_ID/
        echo "Copied: $f"

        # Copy corresponding BAI file
        bai="${f}.bai"
        if [[ -f "$bai" ]]; then
            cp "$bai" RUN_ID/
            echo "Copied: $bai"
        else
            bai="${f%.bam}.bai"
            if [[ -f "$bai" ]]; then
                cp "$bai" RUN_ID/
                echo "Copied: $bai"
            fi
        fi
    fi
done
```

---

## 3. Verify BAM/BAI Counts

Move into the run directory (`RUN_ID`) and confirm that the number of BAM and BAI files matches the number of expected samples:

```bash
echo "BAM files: $(ls *.bam 2>/dev/null | wc -l)"
echo "BAI files: $(ls *.bai 2>/dev/null | wc -l)"
```

---

## 4. Run Qualimap QC/Bamstats

Once everything is prepared, run the following script to generate **Qualimap PDF reports**:

```bash
./qualimap_pdf

TARGET_FILE="/gpfs/user98/bamFiles/REFERENCE_FILES/Target_Region_Hg38_V8_qualimap_modified_no_chr.bed"

# Example: execute on all samples
for FILES in $(ls /gpfs/user98/bamFiles/RUN_ID/*.bam)
# Example: execute on a single sample
#for FILES in $(ls /gpfs/user98/bamFiles/RUN_ID/sample1.bam)
# Example: execute on specific samples
#for FILES in $(ls /gpfs/user98/bamFiles/RUN_ID/{sample1,sample2}.bam)
do
    BASENAME=$(basename "$FILES" .bam)
    qualimap bamqc \
        -bam $FILES \
        --feature-file $TARGET_FILE \
        --collect-overlap-pairs \
        --genome-gc-distr HUMAN \
        -nr 5000 \
        --java-mem-size=20G \
        -nt 6 \
        -outdir /gpfs/user98/bamFiles/qc_reports/RUN_ID/$BASENAME \
        -outfile $BASENAME.pdf \
        -outformat PDF
done
```

### Running in Interactive Job

Run the above script inside an interactive job using `screen`:

```bash
screen -S screenName
qsub -I -A ngsukdkohi -l select=1:ncpus=6:mem=20GB -l walltime=10:00:00
```

* **Walltime** should be adjusted based on the number of samples.
* On average, **3 WES samples take \~1 hour** to process.

---

## 5. Conda Environment Setup

The `qualimap` script should be run inside a **conda environment**.

### Create a new environment:

```bash
conda create \
  -c http://conda.repo.test.hhu.de/bioconda \
  -c http://conda.repo.test.hhu.de/main \
  -c http://conda.repo.test.hhu.de/conda-forge \
  --override-channels \
  --name my_environment
```

### Install required packages:

```bash
conda install \
  -c http://conda.repo.test.hhu.de/bioconda \
  -c http://conda.repo.test.hhu.de/main \
  -c http://conda.repo.test.hhu.de/conda-forge \
  --override-channels \
  $PACKAGE_NAME
```

Typically, the following tools are required for **QC/Bamstats**:

* `qualimap`
* `samtools`

---

## 6. Fixing BAM Files for Qualimap

Sometimes, some BAM files cannot be processed directly with `qualimap`.
In such cases, reheadering is required:

```bash
# Step 1: Rename BAM files
for f in *.bam; do mv "$f" "${f/.bam/_x.bam}"; done

# Step 2: Extract headers
for bam in *.bam
do
    sample=$(basename "$bam" .bam)
    samtools view -H "$bam" > "${sample}_header.sam"
done

# Step 3: Fix @RG tag formatting
for sam in *_header.sam
do
    sed -i '/^@PG/s/@RG\tID:/@RG\\tID:/' "$sam"
done

# Step 4: Reheader BAM files
for bam in *_x.bam
do
    sample=$(basename "$bam" .bam)     # e.g. KB123_x
    base=${sample%_x}                  # strip "_x" → KB123
    samtools reheader "${sample}_header.sam" "$bam" > "${base}.bam"
done
```

⚠️ Run the above commands **on a storage node or in an interactive job (screen session)**.
Make sure you are in the **same conda environment** used for Qualimap (since `samtools` is required).

---

## 7. Collect Final PDF Reports

Once all QC reports are generated, each sample will have its own folder containing two files:

* `<sample>.pdf` → **main QC report**
* `<sample>.txt` → text summary

To collect all PDF reports into a designated directory:

```bash
find /gpfs/user98/bamFiles/qc_reports/RUN_ID -type f -name "*.pdf" -exec cp {} /gpfs/user98/toDirectory/ \;
```

---

## 8. (Optional) Cleanup Temporary Files

After successful BAM reheadering and QC report generation, you may delete temporary files to save space:

```bash
# Remove old BAM files renamed with "_x"
rm *_x.bam

# Remove temporary SAM header files
rm *_header.sam
```

💡 If you’re unsure, back them up instead:

```bash
mkdir backup_tmp
mv *_x.bam *_header.sam backup_tmp/
```

---

## Notes

* Always use **storage nodes** or **interactive jobs (screen)**.
* Normal compute nodes will be slow for copying/processing.
* Each sample report folder contains:

  * `<sample>.pdf` → **main QC report**
  * `<sample>.txt` → text summary

---

✅ Following these steps will result in **Qualimap QC/Bamstats PDF reports** for all WES samples in the run.
