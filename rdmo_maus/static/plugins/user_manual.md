# User Manual: How to use the MAUS features for SMPS

* **Aim of this file:** <br />
  This file presents the features, which have been created during the MAUS project, and how to use them.

* **Short summary:**
    * The MAUS plugins enable the exchange of project information between Software Management Plans (SMPs) and GitHub or GitLab.
    * This shall avoid redundant work in creating and updating SMPs.

---

## Introduction


### Context and background

* Software Management Plans (SMPs) document all these requirements and thus improve software quality and reusability, in a similar way as Data Management Plans (DMPs) enhance research data.
* The Research Data Management Organiser (RDMO) is a well-established tool for creating DMPs and SMPs among the research community.
* The structured information in SMPs is often useful in other contexts and stages of the software project and should be reusable, for example by being shareable with other tools, such as GitHub/GitLab. The other way round, information stored in resources such as GitHub/GitLab could be used to create or update an SMP.
* In project "Machine-AUtomated Support for Software Management Plans" (MAUS), plugins for RDMO have been developed, which enhance the machine-readability and -actionability of SMPs by enabling the exchange of project information between the SMP and GitHub or GitLab


### Usage scenarios

Following two examples for typical use cases:

* **Usage Scenario 1: Export from SMP**
    * Before the start of a software project, an SMP has been created.
    * Afterwards, a GitHub (or GitLab) repository for the software code shall be created. Instead of starting from scratch, the information stored in the SMP shall be reused for creating a first draft of the GitHub repo.

* **Usage Scenario 2: Import to SMP**
    * In the GitHub repo, new information have been added or updated, like additional contributors in the citation file.
    * These new or updated information shall be used to update the existing SMP, or to create a new SMP draft.


## Usage Scenario 1: Export from SMP

Steps for exporting information from an existing SMP to a GitHub repository

* Go to your SMP in RDMO. Click on "GitHub" in the "Export" section of the menu.\
  ![Select Export to GitHub](./img/Scr_20261209T210656.png)
* Choose repo and files to export.\
  ![Export to GitHub options](./img/Scr_20261209T210729.png)
    * Repository: You can either create a new repository or choose an existing repository which shall get updated.
        * Please consider: If you create a new repository, it will be publicly visible. If you prefer a private repository, you can first create an empy one within GitHub, then choose that one for updating.
    * Export choices: You can select several or all of the following files, which shall be created or updated in the repository:
        * README: Markdown file wich contains summary information
        * CITATION: cff file which contains the contributors
        * CodeMeta: JSON-LD file which contains software-related metadata like the contributors
        * SMP Report: HTML file summarizing the content of the SMP. However, in contrast to the default "View answers" view, the question-answer pairs are reformulated to running text.
        * LICENSE: Depending on the license chosen in the SMP, a file named "LICENSE" is created with the license text.
        * RDMO XML: Export of the SMP project as RDMO XML file. This file can be used to re-import.
        * CSV (comma separated): Comma-separated file containing columns for the questions and answers.
* Click on "Export to GitHub". You should not be forwarded to the GitHub repo.\
  ![Forwarded to GitHub](./img/Scr_20261209T210930.png)


## Usage Scenario 2: Import to SMP

Steps for information information from an existing GitHub repository to an SMP.

* Go to the existing SMP which shall be updated, or create a new one (i.e. create new project with SMP catalog).\
  ![Create new project](./img/Scr_20261209T211551.png)
* Click on "GitHub" in the "Import directly" section of the menu.\
  ![Import directly from GitHub](./img/Scr_20261209T211632.png)
* Choose repo and import sources for import.\
  ![Import from GitHub options](./img/Scr_20261209T211710.png)
    * Repository: Below "GitHub repository", up to 10 repositories are shown to wich one has reading access. If the repository of your choice is not listed, you can enter the link in the free text field below.
    * Import choices: You can select several or all of the following files, which shall be used for updating the SMP:
x #hier gehts weiter
        * RDMO XML: Export of the SMP project as RDMO XML file. This file can be used to re-import.
        * CITATION: cff file which contains the contributors
        * CodeMeta: JSON-LD file which contains software-related metadata like the contributors
        * LICENSE: Depending on the license chosen in the SMP, a file named "LICENSE" is created with the license text.
        * Repository dependency graph
        * Repository languages

## Tmp: Material, Links etc, Überlegungen, Notizen

### Links

* GitHub: https://github.com/rdmorganiser/rdmo-plugins-github
* GitLab: https://github.com/rdmorganiser/rdmo-plugins-gitlab
* MAUS: https://github.com/rdmorganiser/rdmo-plugins-maus

### Struktur

* Introduction - background
* Usage scenarios
* Export
* Import
* Further reading
    * Links zu MAUS project, DFG-Seite, RDMO, Readme für Entwickler



