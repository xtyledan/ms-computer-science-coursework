# Portfolio Improvements

## Scope and implementation

Documentation changes based on the prior main commit `c87a50b3026934f382e5553400cd541b8fcbac9c` (476 tracked entries). The review included repository inventory, all six course README files, selected CS-560 module documentation, Sales Guru+ Maven configuration and service/controller source, OS simulator source and the data project notebook. This is a selective source audit, not a line-by-line review of every file.

## Documentation changes

- Root README: recruiter-focused introduction, four featured projects, existing visual references, skills, all six courses and CI navigation.
- Six course README replacements: CS-510, CS-530, CS-540, CS-560, CS-600 and CS-630.
- Two project README replacements: OS Performance and Optimization Simulator; Exploring and Presenting Meaningful Insights.
- New Sales Guru+ project README and this report.
- No coursework, application code or original media changed.

## Featured project rationale

Sales Guru+ shows business application structure and validation. CS-560 provides design and responsive implementation artifacts. The data notebook shows a data quality and analysis workflow. The OS simulator demonstrates system inspection and threading. AI coursework is linked at course level rather than presented as a deployed product. CS-630 is described conservatively because only one module was found.

## Visual evidence

Existing CampusSpot wireframes, desktop/tablet/mobile dashboard captures, accessibility and validation screenshots, Margent Books diagrams and framework UI capture are referenced in their original locations. No images were generated, relocated or newly captured. The CampusSpot and dashboard evidence is not attributed to Project One without verification.

## Screenshot capture checklist

| Application | Capture | Recommended project-relative filename | Placement |
| --- | --- | --- | --- |
| Sales Guru+ | Invoice listing | assets/screenshots/invoice-list.png | Project overview and root |
| Sales Guru+ | Invoice creation and detail | assets/screenshots/invoice-form.png; assets/screenshots/invoice-detail.png | Features |
| Sales Guru+ | Validation feedback | assets/screenshots/invoice-validation.png | Testing |
| CS-560 Project One | Actual wireframes and prototype screens | assets/diagrams/project-one-wireframes.png; assets/screenshots/project-one-prototype.png | Course case study |
| CS-560 Project One | Desktop and mobile implementation | assets/screenshots/project-one-desktop.png; assets/screenshots/project-one-mobile.png | Implementation |
| CS-540 analysis | Verified exported chart | assets/screenshots/population-unemployment.png | Project overview |
| CS-510 simulator | Redacted terminal output | assets/screenshots/resource-summary.png | Project overview |

Use synthetic or redacted data. Do not embed proposed paths until actual files exist.

## Validation and outstanding work

All 79 relative Markdown link and image references in the ten project/course/root README files resolved against the repository tree and planned documentation additions. External URLs, rendered Markdown and image contents were not verified. A local clone failed in the execution environment; builds, tests, runtime screenshots and application configuration were not verified.

Maven dependencies and wrapper presence were checked for Sales Guru+. The data notebook references input CSVs and a requirements file absent from its project inventory. CS-560 Project One source was not found under that course. Review original submissions to establish its specific problem, audience, prototype links and iteration outcomes before adding claims.

Review referenced images for confidential information and confirm captions. Review tracked keystore, application configuration and startup log for sensitive material without disclosing values. Rotate exposed credentials or keys if needed.
