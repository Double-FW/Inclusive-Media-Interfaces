# Inclusive Media Interfaces

Guidance for inclusive audiovisual interfaces and media control across televisions, streaming services, playback interfaces, access services, and relevant physical or connected products.

## Purpose and scope

This repository helps teams design how people discover, configure, navigate, and control audiovisual services and products connected to those experiences. It covers the interface journey and the physical or connected controls where they support media access, independent use, and integration with assistive or environmental systems.

It is for product and UX designers, researchers, broadcasters, streaming providers, platform teams, engineers, assistive-technology specialists, and AI agents working under human authority.

This repository concerns interface and control experiences. Accessible media production and caption/subtitle authoring belong to specialist sources. This repository does not decide legal applicability or establish compliance or conformance.

## Start here

1. Read [AGENTS.md](AGENTS.md) before using these materials in an AI-assisted workflow.
2. Identify the service, device, player, software version, task, access services, input/output methods, and use environment.
3. Use the guide that owns the question:

| Need | Start with |
|---|---|
| TV setup, navigation, content discovery, remote interaction, access-service discovery, spoken output, and evaluation | [Connected_TV.md](Connected_TV.md) |
| Media-specific user control, adjustable interaction, cognitive demand, feedback, and agency | [Accessible_Interactive_Media_Control.md](Accessible_Interactive_Media_Control.md) |
| Custom web video player semantics, controls, keyboard and assistive input, playback feedback, and review | [Accessible_Web_Video_Player_Controls.md](Accessible_Web_Video_Player_Controls.md) |
| Physical controls, environmental control, hardware integration, shared spaces, and connected-product ecosystems | [Physical_and_Connected_Product_Control.md](Physical_and_Connected_Product_Control.md) |
| Cross-platform TV accessibility feature inventory, implementation examples, and recommendations | [TV_Accessibility_Feature_Reference.md](TV_Accessibility_Feature_Reference.md) |

## Repository contents

- [AGENTS.md](AGENTS.md) gives agents metadata and operating rules for source retrieval, scope, evidence, terminology, privacy, and human authority.
- [Connected_TV.md](Connected_TV.md) covers television and connected-TV setup, navigation, remotes, access services, spoken output, documentation, and evaluation.
- [Accessible_Interactive_Media_Control.md](Accessible_Interactive_Media_Control.md) covers media-specific input flexibility, cognitive demand, context-aware feedback, and agency.
- [Accessible_Web_Video_Player_Controls.md](Accessible_Web_Video_Player_Controls.md) covers custom web video player implementation and review, with current source links and evidence limits.
- [Physical_and_Connected_Product_Control.md](Physical_and_Connected_Product_Control.md) covers physical controls, environmental systems, hardware integration, shared spaces, connected ecosystems, and maintenance.
- [TV_Accessibility_Feature_Reference.md](TV_Accessibility_Feature_Reference.md) catalogues cross-platform TV accessibility features, source coverage, design methods, techniques, intended individual outcomes, and evidence limits.
- [LICENSE](LICENSE) contains the repository’s MIT licence.

## Related public Double-FW guidance

These linked repositories were checked as public:

- [Design Thinking: multimodal design (draft for review)](https://github.com/Double-FW/Design_Thinking/blob/main/methodology/multimodal-design/meaning-input-output-and-continuity.md) covers general cross-platform modality choice, transitions, and semantic structure. This repository applies those principles to media and connected controls.
- [Accessible Film, TV and Video Content Production Management](https://github.com/Double-FW/Accessible-Film-TV-and-Video-Content-Production-Management) owns accessible media planning and production.
- [Closed Caption Subtitles](https://github.com/Double-FW/Closed-Caption-Subtitles) owns caption/subtitle authoring and delivery. This repository covers how viewers discover and use those services through interfaces.
- [AVMSD delivery and evidence repository](https://github.com/Double-FW/The-Audiovisual-Media-Services-Directive-AVMSD-) owns regulatory routing and evidence. It does not replace legal advice or determine applicability for a specific service.
- [Inclusive Games Design](https://github.com/Double-FW/Inclusive-Games-Design) owns game-specific interaction and player experience.
- [Terminology and Principles](https://github.com/Double-FW/Terminology-and-Principles) records Double-FW terminology and review status.

Use the owning source for detailed specialist requirements rather than duplicating them here. Check the linked file and current entry status before relying on deep links or terminology.

## Evidence, terminology, and limits

Use [Terminology and Principles](https://github.com/Double-FW/Terminology-and-Principles), beginning with [its current position](https://github.com/Double-FW/Terminology-and-Principles/blob/main/START_HERE.md), for term scope and status. Entries have individual review states; do not assume every glossary entry is adopted.

Keep access-service availability distinct from whether a person can discover, select, activate, and successfully use the service. Keep source-based claims, participant reports, observed behaviour, technical inspection, interpretation, and untested recommendations separate. Do not infer a single preference for a disability group. Synthetic personas, generated scenarios, and agent reviews can help formulate questions; they are not research with disabled people.

The guides describe design aims and questions to evaluate. They do not establish that a product is accessible, tested, or legally conformant. Use applicable standards and legal sources for those assessments, with appropriate evidence and accountable human review.

## Source and migration note

The media-interface guidance was consolidated from [Connected_TV.md](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/Connected_TV.md) and [Accessible_Interactive_Media_Control.md](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/Accessible_Interactive_Media_Control.md) in Inclusive and Effective Design. Those public paths now serve as migration pointers to the canonical guides here. The original interactive-media guidance was split into media interaction and physical/connected product-control modules to keep distinct material discoverable without repeating the TV-specific guide.

Use this repository for future media-interface updates and preserve source provenance when revising consolidated material. Linked and quoted source content remains subject to its own attribution and licence terms; this repository’s MIT licence does not change those terms.

## Hugging Face dataset sync

The repository is the authoring source for the [Inclusive Media Interfaces dataset](https://huggingface.co/datasets/GarethFW/Inclusive_Media_Interfaces). A curated export provides complete guidance documents and heading-level sections with source revision metadata. The two views overlap by design.

GitHub Actions syncs approved changes from the default branch weekly and after changes to the curated files. See [huggingface/SETUP.md](huggingface/SETUP.md) for token setup, scope, and workflow details. The Hugging Face dataset is a derived copy; GitHub remains the source of truth.

## Licence

This repository uses the MIT licence, as stated in [LICENSE](LICENSE).

## About the author

Gareth Ford Williams is a senior leader in accessibility and inclusive design and co-founder of Double FW Ltd. His work spans accessibility, UX, technical standards, assistive technology and inclusive media. At the BBC, he led accessibility and UX work and chaired standards governance, translating research and policy into practical guidance.

## About Double FW Ltd

Double FW Ltd is a UK accessibility and inclusive design consultancy. It helps organisations build accessibility into strategy, governance, brands, products, content and services. Its public repositories provide practical guidance for people and AI-assisted workflows.
