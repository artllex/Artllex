#  artllex

### Data Scientist · Independent Software Developer & Systems Researcher

**My curiosity knows no limits — my capabilities do.**  
**What I cannot do *yet* teaches me what to invent.**

I'm fascinated by the nature of reality — mathematics, physics, information, knowledge — and humanity.  
And then there's music.

I want to discover just how far an individual can go with the right knowledge, mindset and tools. That's why I build systems that expand our ability to learn, explore and create. The age of AI makes this pursuit even more exciting.

---

Business-focused Senior Data Scientist with 5 years of experience across statistics, ML, AI, OLAP-BI & system dev. Experienced in owning analytics domains, leading end-to-end projects and supporting business decision-making.

---

[Data Science](#data-science) · [Applications](#applications) · [Extensions](#extensions) · [VST Workstation](#vst-workstation) · [Fixes & Contributions](#fixes--contributions)

## Data Science

### Business Models

Original Python and R analyses. The three Python projects also include separate synthetic examples.

| Project | Business question | Method |
| --- | --- | --- |
| [CLV · BTYD](https://github.com/artllex/CLV-BTYD) | How often will customers buy again without an explicit cancellation event? | Buy Till You Die models and cohort analysis in R |
| [Customer Return Prediction](https://github.com/artllex/CustomerReturnPrediction/blob/main/train_model_return.py) | How likely is a repeat purchase? | Calibrated LightGBM |
| [Time to Next Purchase](https://github.com/artllex/TimeToNextPurchase/blob/main/train_model_return_pycaret.py) | When do returning customers buy again? | Conditional XGBoost regression |
| [Contact Uplift](https://github.com/artllex/ContactUplift/blob/main/uplift.qmd) | How does the estimated value of successful contact vary by customer? | Cross-fitted X-Learner and incremental value |

### Entity Resolution

**[Household Entity Resolution Algorithm](https://github.com/artllex/HouseholdEntityResolutionAlgorithm)**

When do two customer records belong to the same household? This reconstruction uses nine matching rules and records the evidence behind each link. A Python example shows how shared phone numbers can change the result. A PySpark implementation checks the same matching rules on synthetic records.

### Segmentation & Model Monitoring

| Project | What it does |
| --- | --- |
| [Embedding Comparison](https://github.com/artllex/EmbeddingComparison) | Compares two datasets in one UMAP or t-SNE projection and filters segments without changing the map. |
| [Cluster Profiler](https://github.com/artllex/ClusterProfiler) | Selects the number of clusters by silhouette score and explains what distinguishes each group using Cohen’s d, category lift and KL divergence. |
| [Population Stability Index (PSI)](https://github.com/artllex/PopulationStabilityIndex) | Tracks numeric and categorical drift over rolling windows, identifies which buckets drive the change and reports ROC AUC by segment. |

### Statistical Learning & Preprocessing · Custom Transformers

| Project | What it does |
| --- | --- |
| [PowerStabilizer](https://github.com/artllex/PowerStabilizer) | Selects a transformation from a fitted distribution or estimates Box–Cox or Yeo–Johnson parameters. Includes a distfit example. |
| [OutlierScaler](https://github.com/artllex/OutlierScaler) | Fits candidate distributions with distfit to scale or clip extreme values in each feature. |
| [CollinearityCleaner](https://github.com/artllex/CollinearityCleaner) | Uses VIF to find redundant features and compares Gini impurity or entropy to decide which one to keep. |
| [Imputer](https://github.com/artllex/Imputer) | Selects predictors for predictive mean matching with LightGBM and recursive feature elimination. |
| [ClassResampler](https://github.com/artllex/ClassResampler) | Chooses SMOTE or SMOTENC for training data and leaves validation rows unchanged. |
| [EncoderSelector](https://github.com/artllex/EncoderSelector) | Groups categorical features by cardinality for one-hot or target encoding. |
| [CatTargetEncoder](https://github.com/artllex/CatTargetEncoder) | Preserves pandas labels and row indexes when wrapping a target encoder. |

## Applications

- **[Codex Vault](https://github.com/artllex/CodexVault)** — Manage API keys and passwords on Windows with a desktop app and CLI.
- **[Notarium](https://github.com/artllex/Notarium)** — A desktop workspace for writing and organizing notes. *In development.*

### Utilities

| Project | What it does |
| --- | --- |
| [Codex Meter](https://github.com/artllex/CodexMeter) | Shows Codex usage and reset times in the Windows taskbar and system tray. |
| [BatteryGuard](https://github.com/artllex/BatteryGuard) | Alerts you when your laptop battery crosses a charge threshold. |
| [ThermoSaver](https://github.com/artllex/ThermoSaver) | Monitors CPU temperature on laptops with a Flydigi BS3 Pro cooler. |

## Extensions

### Firefox

#### Lens

| Project | What it does | Get it |
| --- | --- | --- |
| [LingoLens](https://github.com/artllex/LingoLens) | Translate, explain and rewrite selected text on the page. | [GitHub Releases](https://github.com/artllex/LingoLens/releases) |
| [MoneyLens](https://github.com/artllex/MoneyLens) | Hover over a price to convert currencies and cryptocurrencies. | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/moneylens/) |
| [DownloadLens](https://github.com/artllex/DownloadLens) | Sort downloads by filename and website. Requires a Windows helper. | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/downloadlens/) |

#### More Firefox extensions

| Project | What it does | Get it |
| --- | --- | --- |
| [FluidPilot](https://github.com/artllex/FluidPilot) | Set playback loops, preview the timeline and export clips in Fluid Player. | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/fluidpilot/) |
| [Onet Post Companion](https://github.com/artllex/OnetPostCompanion) | Navigate Onet Mail with the keyboard and manage multiple messages at once. | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/onet-post-companion/) |
| [SeatKeeper](https://github.com/artllex/cinema-favourite-seats) | Remember favorite seats at cinemas in Poland. | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/seatkeeper/) |

### VS Code

**[Python Project Creator](https://github.com/artllex/python-project-creator)** helps you set up and extend Python projects in VS Code, from simple scripts to data science and machine learning. [Install from Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=artllex.python-project-creator)

### Codex

**[Word Live](https://github.com/artllex/word-live)** lets Codex edit and format open Microsoft Word documents through a local Windows bridge. [Pre-release](https://github.com/artllex/word-live/releases)

### Terminal

**[Terminal Command Tools](https://github.com/artllex/terminal-command-tools)** lets you select and copy individual commands or their output in Windows Terminal and WezTerm, including over SSH. [GitHub Releases](https://github.com/artllex/terminal-command-tools/releases)

### Windhawk

**[Taskbar Split](https://github.com/artllex/TaskbarSplit)** separates running apps from closed pinned apps on the Windows 11 taskbar. [Install from Windhawk](https://windhawk.net/mods/taskbar-split)

### Windows Explorer

**[RightClick Web Search](https://github.com/artllex/RightClickWebSearch)** adds Google and YouTube searches for file and folder names to the Windows 11 context menu. [GitHub Releases](https://github.com/artllex/RightClickWebSearch/releases)

### AutoHotkey

**[AHK Symbols and Snippets](https://github.com/artllex/AHKSymbolsAndSnippets)** is an AutoHotkey v2 script that adds keyboard shortcuts for symbols, Greek letters and code snippets in SQL, Python and Markdown.

## VST Workstation

**[MIDI Patchline](https://github.com/artllex/MidiPatchline)** · *Prototype*  
A routing editor for MIDI scenes, splits and transposition. It detects Windows MIDI ports and simulates message delivery.

## Fixes & Contributions

### Bug fixes

- [altgr-fix](https://github.com/artllex/altgr-fix) — Workaround for an AltGr and mouse-click conflict in ChatGPT for Windows.
- [taskbar-thermals-fix](https://github.com/artllex/taskbar-thermals-fix) — Independent fixes for Taskbar Thermals visibility, GPU power use and screen capture.

### Modified applications

**[Clipcat](https://github.com/artllex/Clipcat)** is a modified version of [Clipcat for Windows](https://github.com/clipcat-app/clipcat-windows). It improves network detection, pastes photos into Paint or ChatGPT and saves them to the active File Explorer folder. [GitHub Releases](https://github.com/artllex/Clipcat/releases)

### Open source contributions

[Windhawk Mods](https://github.com/artllex/WindhawkMods) — My fork of the [Windhawk mod collection](https://github.com/ramensoftware/windhawk-mods) for contributing changes.


---

*Curiositas infinita, vires finitae.*  
*Quod me impedit, ad inveniendum impellit.*
