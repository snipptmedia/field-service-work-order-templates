# Multi-visit field service work order templates

Use one work order to track a service job from the first call through return visits. Keep the same job ID on every row and give each visit its own visit ID. [Fill in the work order, export your visits to CSV or print a copy](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#form-title) in your browser, or use one of the files below.

[Descargar la orden de trabajo de mantenimiento en Excel o CSV (español)](https://fieldproxy.app/es/plantillas/orden-de-trabajo-de-mantenimiento/). Incluye un registro en blanco y un ejemplo de mantenimiento con tres visitas. En la segunda, el motor está pedido. El registro indica quién debe confirmar que llegó antes de fijar la próxima cita.

| File | When to use it |
| --- | --- |
| [Editable HVAC work order (Word) and filled example](https://fieldproxy.app/industry-packs/hvac/?via=github-readme) | Use one sheet per visit. Record the approved work, the part on order and the next customer update. The example shows what to promise before the motor arrives. |
| [HVAC apprentice exercise (one-page PDF)](https://fieldproxy.app/templates/hvac-apprentice-return-visit.pdf) | Print one sheet per pair. The apprentice writes the customer update while a motor is on order. The dispatcher marks what they still need before booking. A QR code opens the worked handoff. |
| [Offline training pack on Fieldproxy](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#offline-training-pack) | Download one ZIP before a class or shift meeting. It includes the blank forms, the three-visit example, the filled HVAC work order and a handoff exercise for pairs. |
| [Excel visit log on Fieldproxy](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme) | Choose **Download visit log (Excel)** for a blank, filterable workbook. Filter by job ID to see every visit, or by action owner to see who handles the next step. A second tab shows all three visits for `WO-1042`. |
| [Google Sheets visit log](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#google-sheets) | Copy the blank headings or three example visits and paste into cell A1. Filter by job ID to see who owns the next action on the latest visit. |
| [Blank visit log (CSV)](multi-visit-work-order-blank.csv) | Open in Excel or Google Sheets. Add one row per visit and record the outcome, next action, owner and due date. |
| [Worked example (CSV)](multi-visit-work-order-example.csv) | Follow fictional job `WO-1042` through diagnosis, a return delayed by a missing part, and a completed replacement awaiting review. [See the filled HVAC work order and download the PDF](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#hvac-work-order-example). |
| [Fillable work order (PDF)](multi-visit-work-order-form.pdf) | Fill it electronically or print a copy for the crew. |

## Inside a filled work order

In fictional job `WO-1042`, the repair was approved on visit two, but the replacement motor was still on order. The parts coordinator owns the next update on November 27. Dispatch can agree on a return window once the motor arrives.

[![Visit two of WO-1042. The parts coordinator must confirm motor receipt before arranging access for the return visit.](https://fieldproxy.app/assets/fieldproxy/hvac-work-order-example.png)](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#hvac-work-order-example)

## Test a CSV import with one job and three visits

Use the [fictional visit log](multi-visit-work-order-example.csv) in your maintenance system’s import preview. Map `job_id` to the parent work order and `visit_id` to the unique key for each visit. If the importer matches rows on `job_id` alone, successive visits can overwrite one another.

[Compare the original and imported CSV files in your browser](https://fieldproxy.app/tools/compare-csv-files/?via=github-readme). In the practice import, both files have three rows. One visit is missing and another appears twice. Match on `visit_id` to find both problems, then switch to `job_id` to see why it cannot identify a single visit. For a real check, replace both samples with your own exports. The tool runs locally and can save a report with record numbers and changed column names.

Check the preview against these three checkpoints before importing your own records.

| Visit | Status at the end of that visit | Who owns the next action? |
| --- | --- | --- |
| WO-1042-V1 | Waiting for approval | Service coordinator |
| WO-1042-V2 | Waiting for parts | Parts coordinator |
| WO-1042-V3 | Ready for review | Service manager |

You should see one job, three distinct visits and a final review due December 1, 2026. The job is still open at the last handoff. If your system supports only one row per work order, keep the visit log as a separate sheet keyed by `visit_id` and link each visit back to `WO-1042`.

## A handoff to try with your crew

In the HVAC exercise, a customer wants the first appointment tomorrow for a rooftop fan motor. The replacement is on order. What can the dispatcher promise before the part arrives, and who will call the customer back?

At the next visit, the technician fits the motor and records the test results. The site requires a supervisor to approve release. What should the next shift see on the work order while that decision is pending?

[Open the Fieldproxy training exercise and compare your answers with the instructor notes](https://fieldproxy.app/templates/multi-visit-work-order/?via=github-readme#training-exercise).
