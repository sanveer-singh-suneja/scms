# SCMS diagram index

The models below describe the application at the November 2026 repository baseline. PlantUML files provide editable sources for the existing implementation diagrams.

| Diagram | View | Editable source | Scope |
| --- | --- | --- | --- |
| Use case | [SVG](use_case/use_case.svg) | [PlantUML](use_case/use_case.puml) | Student, sports staff and administrator interactions |
| Class | [SVG](class/class.svg) | [PlantUML](class/class.puml) | Flutter authentication classes and dependencies |
| Sequence | [SVG](sequence/sequence.svg) | [PlantUML](sequence/sequence.puml) | Student request, scheduler allocation and booking status |
| Activity | [SVG](activity/activity.svg) | [PlantUML](activity/activity.puml) | Batch ranking and allocation decisions |
| State machine | [SVG](state/state.svg) | [PlantUML](state/state.puml) | Booking lifecycle, including cancellation and no-show |
| Component and system architecture | [SVG](component/component.svg) | [PlantUML](component/component.puml) | Flutter, React, FastAPI, scheduler, services and persistence |
| Deployment | [SVG](deployment/deployment.svg) | [PlantUML](deployment/deployment.puml) | Local demonstration topology and separate public project site |
| Entity relationship | [SVG](er/er.svg) | [PlantUML](er/er.puml) | Tables and foreign keys |
| Data flow | [Current context and logical flows](data_flow/README.md) | [Mermaid in Markdown](data_flow/README.md) | Actors, API processes and logical stores |
| Collaboration | [PDF](collaboration/SCMS_Collaboration_Diagram.pdf) | [TikZ](collaboration/SCMS_Collaboration_Diagram.tex) | Manual allocation from the administrative Slots page |

The collaboration diagram traces [SlotsPage](../../code/web_dashboard/src/pages/admin/SlotsPage.tsx), the [administrator route](../../code/backend/app/routers/admin/slots.py), [role dependencies](../../code/backend/app/core/dependencies.py), the [fairness engine](../../code/backend/app/services/fairness_engine.py) and the [notification service](../../code/backend/app/services/notification.py).

## Historical models

Early designs preserve the previous SSEMS title and proposed interfaces. The implementation uses in-app notification records, a separate Slot table and staff-side QR validation. The early swimlane and sequence represent broader proposed flows. Use the November models above for current behavior.

- [Class PNG](legacy/class.png), [ER JPEG](legacy/er.jpeg), [use-case JPEG](legacy/use-case.jpeg), [sequence PNG](legacy/sequence.png), [activity swimlane JPEG](legacy/swimlane.jpeg)
- [Level 0 DFD JPEG](data_flow/level-0.jpeg) and [Level 1 DFD JPEG](data_flow/level-1.jpeg)
