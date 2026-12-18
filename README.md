### Chenyang Li, MD, MA

Research scientist at **Columbia University**, working where statistics, clinical data and LLMs meet.
I like correct numbers, robust estimators, and fixing bugs in the libraries everyone depends on.

- **Statistical software**: contributor to [statsmodels](https://github.com/statsmodels/statsmodels), mostly GEE and GAM
- **LLM systems**: retrieval and evaluation, LLM inference, AI-agent security
- **Clinical informatics**: de-identification, adverse-event detection from clinical notes, patient-safety analytics
- **Languages**: Python, C++, C, Rust, TypeScript, SQL

---

#### Publications

- [The identification of potent nonopioid analgesics and their potential for perioperative use](https://www.pnas.org/doi/full/10.1073/pnas.2528910123). *PNAS*, 2026.
- [Leveraging Advanced Facial Recognition Technologies to Annotate a Large Corpus of Patient Photos](https://amia.secure-platform.com/symposium/solicitations/102001/sessiongallery/schedule/items/94175). Poster, *AMIA Annual Symposium*.

---

#### Selected open-source contributions

**[statsmodels](https://github.com/statsmodels/statsmodels)**: generalized estimating equations (GEE)
- [`DistributedGEE`](https://github.com/statsmodels/statsmodels/pull/10830): divide-and-conquer GEE for data split across partitions, with robust covariance
- Small-sample inference for GEE: [Kauermann–Carroll covariance and `use_t`](https://github.com/statsmodels/statsmodels/pull/10781), [Fay–Graubard and Morel–Bokossa–Neerchal covariances](https://github.com/statsmodels/statsmodels/pull/10794)
- [MAEE bias-corrected exchangeable correlation](https://github.com/statsmodels/statsmodels/pull/12227)

**statsmodels**: correctness fixes
- [Model-nesting check in regression F, LR and LM tests](https://github.com/statsmodels/statsmodels/pull/12165)
- [Recursive filter in the Hannan–Rissanen bias correction](https://github.com/statsmodels/statsmodels/pull/10712)
- [PHReg default status when rows with missing values are dropped](https://github.com/statsmodels/statsmodels/pull/12187)
- [GLMGam PIRLS convergence](https://github.com/statsmodels/statsmodels/pull/12147) and [GAM penalty derivatives](https://github.com/statsmodels/statsmodels/pull/12186)

**[promptfoo](https://github.com/promptfoo/promptfoo)** (OpenAI): security
- Stop logging [AWS credentials in the SageMaker provider](https://github.com/promptfoo/promptfoo/pull/12353) and [raw HTTP headers](https://github.com/promptfoo/promptfoo/pull/12352)

**[CVE Services](https://github.com/CVEProject/cve-services)**: [field projections in `getFilteredCveId`](https://github.com/CVEProject/cve-services/pull/1916) to cut query load

**[Astryx](https://github.com/meta/astryx)** (Meta): [linear-time email autolink matching](https://github.com/meta/astryx/pull/11306) (co-authored), so pasting a long hash or base64 string no longer freezes the editor for seconds

**[llama.cpp](https://github.com/ggml-org/llama.cpp)**: [web UI fix for the streaming reasoning view](https://github.com/ggml-org/llama.cpp/pull/31966)

---

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" alt="C"/>
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?logo=databricks&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white" alt="GCP"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch"/>
</p>
