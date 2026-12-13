<h1 align="center">Erwin Data Modeler - Database Design and Diagramming Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Erwin Data Modeler - data modeling software, ER diagrams, schema comparison, database design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Erwin Data Modeler on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://judithkelly1985.github.io/erwin-data-modeler/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Erwin Data Modeler

Erwin Data Modeler is a data modeling application from Quest Software for designing, documenting, and comparing relational databases. It supports standards-based ER diagramming, forward and reverse engineering, and model comparison across Windows workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB |
| Network | Local install, optional DB connectivity | Gigabit LAN to database servers |
| Storage | 2 GB free space | 10 GB SSD for models and repositories |
| Database | One supported target (SQL Server, Oracle, etc.) | Mart repository plus multiple targets |

## Recipes

### Recipe 1: Create a Logical Model from a Blank Diagram

Start a new model to sketch entities before generating SQL.

1. Open Erwin Data Modeler and choose **File > New**.
2. Select **Logical** as the model type and pick a target database template.
3. Drag entities from the toolbox onto the diagram canvas and name each one.
4. Add attributes inside each entity and mark primary keys.

**Gotcha:** Switching logical to physical later can rename or retype attributes if the naming standards differ.

### Recipe 2: Reverse Engineer an Existing Database
​
Pull an existing schema into a model to document it.

1. Choose **Tools > Reverse Engineer** and pick your target DBMS.
2. Enter connection details for the live database or point to a DDL script.
3. Select the schemas and tables to import, then run the capture.
4. Review the generated diagram and save the model file.

**Gotcha:** Users without full catalog privileges may see missing tables or columns in the import.

### Recipe 3: Compare Two Models and Sync Changes

Find differences between a dev model and a production model.

1. Open the base model and choose **Tools > Complete Compare**.
2. Set the base model and the compare model in the dialog.
3. Select the object types to diff (tables, columns, indexes).
4. Review the difference tree, then generate an alter script or merge selected items.

**Gotcha:** Resolving conflicts in the wrong direction overwrites the base model, so verify the arrow before merging.

### Recipe 4: Generate a DDL Script from a Physical Model

Produce CREATE TABLE statements for deployment.

1. Open the physical model and choose **Tools > Forward Engineer > Schema Generation**.
2. Pick the target DBMS and set the output to a script file.
3. Choose which tables, indexes, and constraints to include.
4. Run generation and open the resulting .sql file in your database client.

**Gotcha:** Default tablespace or storage clauses from the template may not exist on the target server.

### Recipe 5: Validate the Model Against Naming Standards

Check object names before a design review.

1. Open the model and choose **Tools > Names > Model Naming Options**.
2. Load or define the naming standard for entities and attributes.
3. Run **Tools > Names > Validate Names** on the whole model.
4. Review the report and rename flagged objects.
​
**Gotcha:** Abbreviation lists must match the standard exactly or valid names get flagged as violations.

### Recipe 6: Publish a Diagram to PDF for Review

Share a readable diagram with stakeholders who lack the tool.

1. Open the diagram and arrange entities so lines do not overlap.
2. Choose **File > Print** and select a PDF printer.
3. Set page size, orientation, and scaling to fit the diagram.
4. Export and check that relationship labels remain legible.

**Gotcha:** Very large models split across many pages unless you scale down, which can make text unreadable.

## FAQ

### How do I connect a model to a Mart repository?

Use **Mart > Open** and enter the repository connection details configured by your administrator. Models saved to the Mart are versioned centrally rather than stored as local files.

### Can I import a model from another modeling tool?

Erwin Data Modeler imports XMI and certain vendor-specific formats through **File > Import**. Results vary by source tool, so check entity and relationship counts after import.

### What file extension do local models use?

Local models are saved with the .erwin extension. Older .er1 files can be opened and saved forward to the current format.

### How do I keep two modelers from editing the same model at once?

Store the model in a Mart repository and use its locking and versioning features. Local .erwin files have no built-in conflict protection.

## Notes

Erwin Data Modeler is a commercial product of Quest Software. Windows, SQL Server, and Oracle are trademarks of their respective owners. Feature names and menu paths reflect recent releases and may differ slightly by version.

<!-- m:183408d68d -->

