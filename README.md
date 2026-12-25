# AROMA data submission

Version 0.3. Applies to UoM, EES, LU, UoR, WYT and SFH.

## Materials

- [Blank workbook](https://github.com/trivedi-group/aroma-submission-guidance/raw/main/templates/Submission%20template%20v2.xlsx)
- [Filled example workbook](https://github.com/trivedi-group/aroma-submission-guidance/raw/main/templates/Example%20filled%20workbook%20v2.xlsx). All values are synthetic.
- [Filled gas-phase example workbook](https://github.com/trivedi-group/aroma-submission-guidance/raw/main/templates/Example%20gas-phase%20workbook%20v2.xlsx) for online platforms (CITOF, PTRMS). All values are synthetic.
- [Blank CSV sheets](templates) and the examples as CSV ([offline](example/LU), [gas-phase](example/EES))
- [Checker](checker) with instructions

## Procedure

Complete steps 1 to 5 for every batch (Figure 1).

<div>&nbsp;</div>

<p><img src="images/01-workflow.png" alt="Figure 1. Workflow for each batch."><br>
<b>Figure 1.</b> Workflow for each batch.</p>

<div>&nbsp;</div>

### Step 1. Fill in the workbook

1. Open the blank workbook. Use the filled example as a guide.
2. Enter one row in sample_manifest for each tube analysed.
3. Enter one row in run_manifest for each injection.
4. Enter one row in file_manifest for each file.
5. Enter one row in calibration_points for each compound in each run. CITOF needs one row for each reagent ion too.
6. For CITOF and PTRMS follow the rules under Online platforms.
7. Select codes from the drop-down lists. Cells with a list accept only allowed codes.

<div>&nbsp;</div>

<p><img src="images/02-sheet-links.png" alt="Figure 2. Links between sheets. Each sheet points to the one before it by identifier."><br>
<b>Figure 2.</b> Links between sheets. Each sheet points to the one before it by identifier.</p>

<div>&nbsp;</div>

<p><img src="images/03-sample-manifest.png" alt="Figure 3. sample_manifest. The sample_id identifies the tube. A spiked sample (SPK) names its source standard in parent_std_id."><br>
<b>Figure 3.</b> sample_manifest. The sample_id identifies the tube. A spiked sample (SPK) names its source standard in parent_std_id.</p>

<div>&nbsp;</div>

<p><img src="images/04-run-manifest.png" alt="Figure 4. run_manifest. The run_id equals the raw file name without its extension."><br>
<b>Figure 4.</b> run_manifest. The run_id equals the raw file name without its extension.</p>

<div>&nbsp;</div>

<p><img src="images/05-responses.png" alt="Figure 5. calibration_points. The response is the value from the laboratory's own software. use_for_lod marks the low points used for the detection limit. in_range marks the points inside the linear range."><br>
<b>Figure 5.</b> calibration_points. The response is the value from the laboratory's own software. use_for_lod marks the low points used for the detection limit. in_range marks the points inside the linear range.</p>

<div>&nbsp;</div>

### Step 2. Name the raw files

1. Name each file as shown in Figure 6.
2. Zip each vendor folder into one file with the same name stem.

<div>&nbsp;</div>

<p><img src="images/06-file-name.png" alt="Figure 6. Raw file name. Example: LU_TDGCMS_20270209_SMP0000123-A1_R01_0042.raw"><br>
<b>Figure 6.</b> Raw file name. Example: LU_TDGCMS_20270209_SMP0000123-A1_R01_0042.raw</p>

<div>&nbsp;</div>

<table>
<caption><b>Table 1.</b> Sample ID prefixes.</caption>
<thead>
<tr><th>Prefix</th><th>Sample type</th><th>Issued by</th><th>Example</th></tr>
</thead>
<tbody>
<tr><td>STD</td><td>Standard</td><td>UoM</td><td>STD0000003</td></tr>
<tr><td>SPK</td><td>Spiked sample</td><td>Laboratory, own block</td><td>SPK0200003</td></tr>
<tr><td>BLK</td><td>Blank</td><td>Laboratory, own block</td><td>BLK0200001</td></tr>
<tr><td>QCP</td><td>Pooled QC</td><td>Laboratory, own block</td><td>QCP0200001</td></tr>
<tr><td>SMP</td><td>Real sample</td><td>Laboratory, own block</td><td>SMP0200001</td></tr>
</tbody>
</table>

<div>&nbsp;</div>

<table>
<caption><b>Table 2.</b> Blocks for SPK, BLK, QCP and SMP numbers.</caption>
<thead>
<tr><th>Laboratory</th><th>First</th><th>Last</th></tr>
</thead>
<tbody>
<tr><td>UoM</td><td>1</td><td>100000</td></tr>
<tr><td>EES</td><td>100001</td><td>200000</td></tr>
<tr><td>LU</td><td>200001</td><td>300000</td></tr>
<tr><td>UoR</td><td>300001</td><td>400000</td></tr>
<tr><td>WYT</td><td>400001</td><td>500000</td></tr>
<tr><td>SFH</td><td>500001</td><td>600000</td></tr>
</tbody>
</table>

<div>&nbsp;</div>

### Step 3. Convert to mzML

1. Convert a copy of each raw file to mzML with ProteoWizard msconvert.
2. Enter the converter and its version in file_manifest.
3. Skip this step for files that msconvert cannot read, such as CI-TOF .h5 files. Their raw file still needs its row in file_manifest.

### Step 4. Check

1. Run the [checker](checker) on the filled workbook.
2. Correct every error and run the checker again until the last line is PASS.

### Step 5. Submit

1. Submit the filled workbook, the raw files with their SHA-256 checksums, and the mzML files.
2. Upload location and method. To be confirmed by UoM.

### Output

AROMA loads all submissions into one database, derives the detection limits and other values in the same way for every laboratory, and updates the OlfactoCards.

<div>&nbsp;</div>

<p><img src="images/07-card.png" alt="Figure 7. OlfactoCard built from the synthetic demonstration data."><br>
<b>Figure 7.</b> OlfactoCard built from the synthetic demonstration data.</p>

## Rules

### Identifiers

1. Use AROMA-NNNNNN for compounds, with 6 to 8 digits. The registry issues them. Laboratories never create them.
2. Use STD followed by 7 digits for standards. UoM issues all of them.
3. Use SPK, BLK, QCP and SMP followed by 7 digits for spiked samples, blanks, pooled QC and real samples. Issue them from the laboratory's own block (Table 2).
4. Record the source standard of every spiked sample in parent_std_id.
5. Use A followed by 1 or 2 digits for the aliquot, for example A1. Give each laboratory its own aliquot number for a tube.
6. Write codes in capital letters and digits. Do not use underscores in codes.

### Barcoded standards

UoM labels every standard centrally, so that a scan at the instrument gives the same identifier that appears in the file name and in the workbook.

1. UoM applies a Code 128 barcode to every standard vial or tube before dispatch.
2. The barcode encodes the standard ID, a hyphen and the aliquot, for example STD0000123-A1. This is the SAMPLEID-ALIQUOT part of the raw file name (Figure 6). The same text is printed in readable characters beside the barcode.
3. A laboratory that decants a standard into a new tube labels it with the same standard ID, its own aliquot number and the same Code 128 format.
4. Scan the barcode when the tube is entered into the acquisition sequence. Use the scanned text in the raw file name and in the sample_id and aliquot columns of sample_manifest and run_manifest. Do not retype it.
5. Never reuse a code for a different tube. Replace a damaged label with a new print of the same text.
6. Do not put the SOP or its version in the barcode. Record sop_id and sop_version for every injection in run_manifest.
7. Laboratories may label SPK, BLK, QCP and SMP samples in the same way. This is not required.

### Raw file names

Use the pattern LAB_PLATFORM_YYYYMMDD_SAMPLEID-ALIQUOT_Rnn_RUNNO.ext (Figure 6). Where a file holds timed collection, add _Tn after the aliquot, as in LAB_PLATFORM_YYYYMMDD_SAMPLEID-ALIQUOT_Tn_Rnn_RUNNO.ext.

1. Do not repeat the sample type. The sample ID prefix gives it.
2. Write the replicate as Rnn and the run number with 4 digits. The run number is unique within the laboratory and day.
3. Write Tn with n from 1 to 24, the number of hours of collection that the single file holds. SFH must always include it, for example SFH_PTRMS_20270209_SMP0500001-A1_T6_R01_0042.raw. Other laboratories may include it.
4. Zip each vendor folder (.d or .raw directory) into one file with the same name stem.
5. Do not use spaces.
6. Save a corrected file as a new file with a new run number. Do not overwrite or rename a submitted file.
7. Keep each batch in a folder named YYYYMMDD_Bnn.
8. Make the run_id in the run_manifest sheet equal to the file name without its extension.

### Formats

1. Raw data. Keep the vendor file unaltered, zipped per run. A single-file format such as .h5 needs no zip.
2. Open copy. Convert to mzML with ProteoWizard msconvert where it can read the raw file. Record the converter and its version in the file_manifest sheet. Where it cannot, as for CI-TOF .h5 files, submit the .h5 file as raw_vendor and leave out the mzML file. This is an interim exception until an open copy can be made another way. Send a short note that says which data sets in the file hold the spectra, the mass axis, the time axis and the reagent ion channel, as a .txt file of kind log. Convert one file and report whether the ion mobility dimension is kept before the first batch.
3. Tables. Use the workbook. For tables over about 50,000 rows use UTF-8 CSV with the same headers.
4. Write dates as YYYY-MM-DD. Write date and time as ISO 8601 with a UTC offset, typed as text.
5. Use a decimal point.
6. Do not enter human-linked metadata or session-level perception data. They stay in the controlled tier.

### Compound responses

Each laboratory processes its own raw data and reports one response per run and compound, and per reagent ion and step where these apply.

1. Set instrument_id, method_id and sop_id for the laboratory itself. Use one fixed code for each. Every laboratory follows its own SOP.
2. Record processing_software and processing_version for every run.
3. Record quant_ion for every response. This is the m/z of the ion, or the transition, whose signal is the response. Where the response is the sum of several ions of one compound, list them separated by semicolons.
4. Set use_for_lod and in_range from the laboratory SOP.
5. List untargeted features in the features sheet. Keep unassigned features.
6. Keep the raw and mzML files with their checksums. AROMA may reprocess them centrally.

### Online platforms

These rules apply to CITOF and PTRMS.

1. Use one platform code for the instrument. Record the channel in reagent_ion (iodide, bromide, benzene or acetone) on every CITOF response, feature and estimate. Keep all channels in one workbook.
2. In sample_manifest leave sorbent, volume_ml, flow_ml_min, storage_duration_h and transport_conditions blank. Enter the start and end of the sampled period, the inlet, the temperature and the relative humidity.
3. Do not type a mixing ratio. AROMA derives it for each compound from the certified concentration of the standard, the liquid flow and the gas flow. Leave delivered_volume_ul blank.
4. Record the liquid flow, the total gas flow after any dilution, the averaging time, and the reference temperature and pressure of the gas flow controller in gas_flow_ref_temp_c and gas_flow_ref_pressure_kpa.
5. Where each concentration step is its own raw file, give each file its own run and enter the flows in run_manifest. Leave calibration_steps empty.
6. Where one raw file holds several steps, keep one run_id for the file. Enter one row per step in calibration_steps and give the step_no on each response. Leave the flows in run_manifest blank, but still enter the reference temperature and pressure there.
7. Use response_basis area_norm for a signal normalised to the reagent ion signal. Do not mix bases for one compound and channel.
8. Report one response per compound, reagent ion and step. Use one ion, or the sum of several ions from the same channel, in the same way in every run. Do not sum across reagent ions. The features sheet can list the separate ions.
9. Do not calculate LOD or LOQ. AROMA derives both for each compound and channel from at least five different mixing ratios marked use_for_lod.
10. Report compounds found in real air in the features sheet. calibration_points holds standard and spiked runs only.
11. Use sensitivity_estimates only for compounds beyond the panel that have no calibration. The card shows them separately, marked as estimates.

### Checks

The checker tests every column, the links between sheets, the agreement between file names and the run_manifest, that an amount or a mixing ratio can be derived for every response, and that each sample ID lies in an allocated block. Correct every error before submitting.

### Retained records

Keep blanks, failed runs and runs excluded after QC. Mark them with run_status and a note. AROMA retains and counts them on the card.

## Workbook sheets

One sheet per table. * marks a required column. Complete an optional sheet only when the data exist. Allowed codes are in the Vocabularies sheet and in the tables below.

### sample_manifest

One row per aliquot analysed by the laboratory. The mandatory collection fields are required for every sample type except standards. Sorbent, volume, flow, storage and transport are not required for an aliquot that is measured only on online platforms (CITOF, PTRMS).

Columns: sample_id*, aliquot*, sample_type*, matrix_code*, parent_std_id, holding_lab*, collection_datetime*, collection_end_datetime, collection_device*, sorbent*, volume_ml*, flow_ml_min*, temperature_c*, rel_humidity_pct*, storage_duration_h*, transport_conditions*

### sample_attributes (optional)

Stream-specific fields in long format, so a new matrix needs a new vocabulary entry and not a new column.

Columns: sample_id*, aliquot*, attribute*, value*

### run_manifest

One row per acquisition. The run_id is the file name without its extension and encodes lab, platform, date, sample, aliquot and run number.

Columns: run_id*, lab*, platform*, run_date*, sample_id*, aliquot*, run_no*, replicate*, batch_id*, run_type*, run_status*, status_note, injection_datetime*, run_end_datetime, instrument_id*, method_id*, sop_id*, sop_version*, delivered_volume_ul, liquid_flow_ul_min, gas_flow_l_min, gas_flow_ref_temp_c, gas_flow_ref_pressure_kpa, averaging_time_s, processing_software*, processing_version*, internal_standard

### file_manifest

One row per file, raw or exported. Every run with run_status ok needs its raw_vendor row. An mzML row is needed only where msconvert can read the raw file. Raw vendor folders are archived as a single zip so that one checksum covers them.

Columns: file_name*, run_id, kind*, sha256*, size_bytes*, uri, converter_version

### calibration_steps (optional)

One row per concentration step, only for a raw file that holds several steps. A file that holds one step needs no row here, and its flows go in run_manifest.

Columns: run_id*, step_no*, start_datetime*, end_datetime*, liquid_flow_ul_min, gas_flow_l_min, averaging_time_s

### calibration_points (optional)

One response per run and compound, and per reagent ion and step where these apply. The amount is never typed by the laboratory. For offline platforms it is derived from the standard registry and the delivered volume. For online platforms the mixing ratio is derived from the standard registry, the liquid flow and the gas flow.

Columns: run_id*, aroma_id*, reagent_ion, step_no, response*, response_basis*, quant_ion*, use_for_lod*, in_range*

### features (optional)

Harmonised feature table, one row per run and feature. Unassigned features are kept, with a blank aroma_id.

Columns: run_id*, feature_id*, reagent_ion, aroma_id, rt_min, mz*, adduct, area, area_is_ratio, id_level, snr, flags

### sensitivity_estimates (optional)

Estimated LOD and LOQ for compounds beyond the panel that have no calibration. Shown on the card separately and marked as estimates. The compound needs an AROMA ID.

Columns: lab*, platform*, aroma_id*, reagent_ion, lod_estimate*, loq_estimate*, mixing_ratio_unit*, averaging_time_s, estimate_basis*

### ccs_results (optional)

One row per laboratory, platform, compound, adduct, buffer gas and method. The expanded uncertainty states its coverage factor.

Columns: lab*, platform*, aroma_id*, adduct*, buffer_gas*, method*, calibrant*, ccs_a2*, expanded_uncertainty_a2*, coverage_factor*, n_replicates*, confidence*

## Allowed codes

### Laboratories

| code | name |
|---|---|
| UOM | University of Manchester, Chemistry |
| EES | University of Manchester, Earth and Environmental Sciences |
| LU | Loughborough University |
| UOR | University of Reading |
| WYT | University of Manchester breath laboratory at Wythenshawe Hospital |
| SFH | Salford House |

### Platforms

| code | name |
|---|---|
| GCQTOF | Gas chromatography quadrupole time-of-flight mass spectrometry |
| TDQQQ | Thermal desorption GC triple quadrupole mass spectrometry |
| TDGCMS | Thermal desorption gas chromatography mass spectrometry |
| GCMS | Gas chromatography mass spectrometry |
| TDGCO | Thermal desorption GC with olfactometry port |
| IMMS | Ion mobility mass spectrometry |
| DESI | Desorption electrospray ionisation mass spectrometry |
| CITOF | Chemical ionisation time-of-flight mass spectrometry |
| PTRMS | Proton transfer reaction mass spectrometry |

### Matrices

| code | display |
|---|---|
| neat | neat |
| sebum | sebum |
| breath | breath |
| food | food |
| fridge_air | fridge air |
| outdoor_air | outdoor air |
| test_house_air | test house air |

### Run types

| code |
|---|
| std |
| blank |
| qc |
| sample |
| spiked |

### Run status

| code |
|---|
| ok |
| failed |
| excluded |

### Reagent ions

| code |
|---|
| iodide |
| bromide |
| benzene |
| acetone |

### Response basis

| code |
|---|
| area |
| area_ratio_is |
| height |
| area_norm |

### File kinds

| kind | extension |
|---|---|
| raw_vendor | raw |
| raw_vendor | d.zip |
| raw_vendor | raw.zip |
| raw_vendor | wiff |
| raw_vendor | wiff.zip |
| raw_vendor | qgd |
| raw_vendor | lcd |
| raw_vendor | h5 |
| mzml | mzML |
| mzml | mzML.gz |
| feature_table | csv |
| feature_table | parquet |
| log | txt |
| other | zip |

## Further information

[Data dictionary](DATA_DICTIONARY.md) lists every column with its type and rules.
