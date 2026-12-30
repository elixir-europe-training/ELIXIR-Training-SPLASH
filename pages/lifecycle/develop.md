---
title: Develop
contributors: [Mark Fernandes, Helena Schnitzer, Alexander Botzki, Mihail Anton, Elin Kronander, Jeanne Wilbrandt, Bruna Piereck, Geert van Geest, Kristen Schroeder, Junhao Chen]
---

This stage involves defining how to achieve the learning outcomes, and translating the designed learning experiences into tangible materials such as presentations, exercises, and guidelines for group discussions. There should be a feedback loop between [design](design.md) and development phases to ensure iterative improvement. 

When developing training material, it is crucial to assign clear roles and responsibilities to team members. Specify which parts of the material a person or group will develop, and select an appropriate learning environment and platforms for developing, storing, and sharing materials. An essential aspect of this stage is describing the materials in a standardized way, with structured metadata such as [Bioschemas](https://bioschemas.org), that will enhance the findability and accessibility of the materials. Additionally, special considerations should be given to how the material will be shared, including any reused materials. Finally, the choice of platform for delivering exercises should be user-friendly, so that trainees have an easy technical setup. 

The [FAIR principles](https://go-fair.org) (Findability, Accessibility, Interoperability, and Reusability) play a crucial role in the development process, and should guide the organization and management of all training assets. For detailed guidance, refer to [FAIR training handbook](https://elixir-europe-training.github.io/ELIXIR-TrP-FAIR-training-handbook/) and the training course provided by ELIXIR, which offers comprehensive insights into designing FAIR-compliant training materials [here](https://elixir-europe-training.github.io/ELIXIR-TrP-FAIR-Material-By-Design/).

<center><img src="assets/img/develop-card2.png" alt="pedagogic considerations" width="300"/> <img src="assets/img/develop-card.png" alt="logistic considerations" width="300"/></center>

## What are the pedagogical aspects?

[Pedagogical aspects of developing training](https://elixir-europe-training.github.io/ELIXIR-TrP-GOBLET-Train-the-Trainer/session_1#session-1---part-v---six-strategies-for-effective-learning) include organizing for and building in inclusivity, engagement, effective content, and mechanisms for improvement.

- **Assessing Learning Outcomes**: Use to develop content and if needed revisit the learning outcomes definition. 
- **Logical Structure**: Organise training content in a logical and coherent manner, ensuring smooth progression from one topic to the next.
- **Effective Signposting**: Use clear headings, subheadings, and visual cues to guide learners through the material.
- **Diverse Learning Materials**: Utilise a variety of material formats, such as text, visuals, videos, and interactive exercises, to promote learning.
- **Engaging Activities**: Incorporate hands-on activities and interactive elements to enhance learner engagement and retention.
- **Formative Assessment**: Regularly [assess learner understanding](https://elixir-europe-training.github.io/ELIXIR-TrP-GOBLET-Train-the-Trainer/session_4#session-4---part-ii---what-is-assessment) through quizzes, polls, or short exercises to identify knowledge gaps and provide timely feedback.
- **Teaching aids**: Instructor notes and presenters notes or transcripts should be developed and stored in the same location as presentations and exercises, to facilitate future reuse.
- **Inclusive Design**: Consider the needs of diverse learners by providing alternative formats and accessibility features, such as video captions, screen-reader-friendly structure, and [colourblind-safe colour palettes](https://doi.org/10.1038/s41467-020-19160-7). See [Dogucu, Johnson, & Ott (2023)](https://doi.org/10.1080/26939169.2023.2165988) for a practical framework for creating accessible and inclusive teaching materials.
- **Continuous Improvement**: Revisit the [lesson plan](https://elixir-europe-training.github.io/ELIXIR-TrP-GOBLET-Train-the-Trainer/lesson_plan) frequently to guide effective development. Integrate mechanisms to gather feedback from learners and trainers to identify areas for further development of the materials (see also [evaluate](evaluate.md)).


## What are the logistical aspects?

Logistical considerations during training material development include choices of technical infrastructures, coordination of the trainer team, and ensuring that assets are annotated and FAIR.

- **Team Coordination** Plan regular meetings and use common channels. Clearly define roles and responsibilities in the team for accountability and to streamline workflows.
- **Asset Overviews** Create a list of necessary items or assets required for all exercises and interactions, e.g. Mentimeter, pens, games, flipcharts, web applications for exercises, etc.
- **FAIR** Use the [FAIR by Design approach](https://elixir-europe-training.github.io/ELIXIR-TrP-FAIR-Material-By-Design/) to organise and manage training assets. Use standard vocabulary and define structured metadata (e.g. [Bioschemas](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011120)) for your materials. Include full citations and define clear licenses for reused and newly developed materials. 
- **Content Organization** Choose a structured organization for organizing and managing training content, such as a [GitHub](https://github.com) repository or e-learning platform.
- **Quality Assurance**: Build in a review process to ensure quality and accuracy of developed training materials. 
- **Citations and Findability** Define the release version of the material and store it in a repository like [Zenodo](https://zenodo.org) to ensure version control and accessibility. Additionally, register material in a web-accessible aggregator like [TeSS](https://tess.elixir-europe.org/).

Technical infrastructure is a large logistical consideration during development:

  - **Video Storage and Servers** Choose platforms for storing and hosting training videos, datasets etc. that serve the purposes of your training.
  - **Data Accessibility** Define how learners will be provided access to datasets and software tools. Conduct test runs to ensure that these processes work, and be aware of maintenance windows for selected platforms.
  - **Exercise Setup** Create and test computer environments and installation instructions for hands-on exercises. Ensure that these are functional for different operating systems.  
  - **Data Security** Implement robust measures to protect sensitive data and participant information. This also includes responses or submitted exercises that you gather throughout your course delivery.


## Related resources: 

{% include related-resources.html tag="develop" %}

## References	
- [Train-the-Trainer Concept on Research Data Management](https://doi.org/10.5281/zenodo.13927613)
- [FAIR training by design course](https://elixir-europe-training.github.io/ELIXIR-TrP-FAIR-Material-By-Design/)
- [Bioschemas training profiles: A set of specifications for standardizing training information to facilitate the discovery of training programs and resources.](https://doi.org/10.1371/journal.pcbi.1011120)
- [Methodology for FAIR-by-Design Training Materials Filiposka, S., Green, D., Mishev, A., et al. (2023)](https://zenodo.org/records/8305540)
- [Backward design](https://pdfs.semanticscholar.org/03e8/20730a873e7f44dbb1f64e4f047b9b321460.pdf)
- [Active learning increases student performance in science, engineering, and mathematics](https://doi.org/10.1073/pnas.1319030111)
- [The Tyranny of Content: “Content Coverage” as a Barrier to Evidence-Based Teaching Approaches and Ways to Overcome It](https://doi.org/10.1187/cbe.19-04-0079)
- [The power of feedback](https://doi.org/10.3102/003465430298487)
- [Inclusive instructional practices: Course design, implementation, and discourse](https://doi.org/10.3389/feduc.2021.602639)
- [Framework for Accessible and Inclusive Teaching Materials for Statistics and Data Science Courses (Dogucu, Johnson, & Ott, 2023)](https://doi.org/10.1080/26939169.2023.2165988)
- [The misuse of colour in science communication (Crameri, Shephard, & Heron, 2020)](https://doi.org/10.1038/s41467-020-19160-7)
- [Universal Design for Learning Guidelines](https://udlguidelines.cast.org/)


