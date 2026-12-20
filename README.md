<div align="center">
  <img height="150" src="https://media.giphy.com/media/M9gbBd9nbDrOTu1Mqx/giphy.gif" alt="Person coding" />

  <h1>Dev Patel 👋</h1>

  <p>B.Tech CSE '29 · Nirma University, India</p>
  <p><b>AI Systems · ML Infrastructure · Open Source</b></p>

  <p>
    <a href="https://github.com/devnp2007">GitHub</a> ·
    <a href="mailto:devnp2007@gmail.com">Email</a> ·
    <a href="https://www.linkedin.com/in/dev-patel-bb0a19206/">LinkedIn</a> ·
    <a href="https://leetcode.com/u/devnp2007/">LeetCode</a>
  </p>
</div>

---

### 👨‍💻 About

I'm a Computer Science undergraduate focused on understanding and improving the systems behind modern AI. My core interests center on LLM inference and serving systems (including vLLM and SGLang), GPU computing and performance optimization (CUDA, Triton), ML frameworks, compilers, and runtimes (PyTorch), and distributed training and AI infrastructure. On the side, I'm also curious about agentic AI, backend engineering, and cloud infrastructure. I'm actively building fundamentals in these areas through coursework, profiling, and open-source contributions.

---

### 🔧 Open Source

My primary open-source focus has been on **Kornia (`kornia-rs`)** and **Apache Airflow**. Individual PR links are included where verified; live filtered links show current status for every pull request.

#### [kornia/kornia-rs](https://github.com/kornia/kornia-rs) — Rust · Image Processing & Systems
<sub>[All PRs by @devnp2007](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3Adevnp2007)</sub>

- **AArch64 SIMD performance:** Added an `aarch64` NEON path for `pyrdown_u8` via `wide` (`perf(imgproc)`).
- **`no_std` & feature gating:** Worked on `no_std` support with optional `std` and `rand` features in `kornia-algebra` (`feat(algebra)`).
- **Allocation-free SIFT API:** Worked on `detect_and_compute_into` for bounded-memory, preallocated keypoint extraction (for issue [#1588](https://github.com/kornia/kornia-rs/issues/1588)).
- **Correctness & parity testing:** Added `libm` vs `std` Lie group `exp`/`log` parity tests and filed the follow-up feature issue to exercise the `libm` math path on round-trips.
- **API compatibility CI:** Contributed `cargo-semver-checks` CI checks to report public API breaks, flag removed publishable crates, add `workflow_dispatch` base-ref handling with crate-input guards, and follow up on `#1529`.
- **Bug triage:** Reproduced and tested `kornia-apriltag` across `DecodeTagsConfig::all()`, individual tag families, debug/release builds, and parameter sweeps on `aarch64-unknown-linux-gnu` ([#1743](https://github.com/kornia/kornia-rs/issues/1743)).

#### [apache/airflow](https://github.com/apache/airflow) — Python · TypeScript · Workflow Orchestration
<sub>[All PRs by @devnp2007](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Adevnp2007)</sub>

- **Deadline callback recovery (`Open`):** [PR #79418](https://github.com/apache/airflow/pull/79418) — Recover deadline callbacks whose single-use token was exchanged but that never started (for [#76735](https://github.com/apache/airflow/issues/76735)).
- **Asset Deadlines (`Open`):** [PR #77023](https://github.com/apache/airflow/pull/77023) — Add Asset Deadlines support across `task-sdk`, scheduler, and REST API (for [#76997](https://github.com/apache/airflow/issues/76997)). Follow-up UI tab for producer contracts and consumer deadlines: [PR #77047](https://github.com/apache/airflow/pull/77047).
- **Remote logging & reliability:** Worked on skipping duplicate S3 log appends when the remote log already ends with the payload, reading kept local task logs for finished tasks after failed remote uploads, and logging a warning when trigger `cleanup()` raises an exception (issue [#77049](https://github.com/apache/airflow/issues/77049)).
- **Observability:** Renewed OpenTelemetry `context_carrier` on task retry.
- **Task state handling:** Worked on avoiding clearing downstream tasks when marking a task or task group failed, alongside root-cause analysis on [#78689](https://github.com/apache/airflow/issues/78689).

---

### 📂 Selected Repositories

- **[My_Leetcode_Solutions](https://github.com/devnp2007/My_Leetcode_Solutions)** — C++ solutions to LeetCode problems.
- **[deep-ml](https://github.com/devnp2007/deep-ml)** — Machine learning and deep learning problem implementations.

---

### ⚙️ Stack

<sub>Technologies used in active contributions or current learning.</sub>

**Languages**  
![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=c9d1d9) ![C++](https://img.shields.io/badge/C%2B%2B-161b22?style=flat-square&logo=cplusplus&logoColor=c9d1d9) ![Rust](https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=c9d1d9)

**AI Systems**  
![PyTorch](https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=c9d1d9) ![CUDA](https://img.shields.io/badge/CUDA-161b22?style=flat-square&logo=nvidia&logoColor=c9d1d9) ![Triton](https://img.shields.io/badge/Triton-161b22?style=flat-square) ![vLLM](https://img.shields.io/badge/vLLM-161b22?style=flat-square)

**Infrastructure**  
![Linux](https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=c9d1d9) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=c9d1d9) ![AWS](https://img.shields.io/badge/AWS-161b22?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=c9d1d9)

---

### 📚 Learning

- **Andrew Ng's Machine Learning Specialization** — Completed
- **Andrew Ng's Deep Learning Specialization** — Nearing completion
- **AWS Cloud Practitioner Essentials** — Currently Ongoing

---

### 📫 Contact

[GitHub](https://github.com/devnp2007) · [devnp2007@gmail.com](mailto:devnp2007@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dev-patel-bb0a19206/) · [LeetCode](https://leetcode.com/u/devnp2007/)
