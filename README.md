<a href="https://zafkielportfoliov2.vercel.app/"><img src="assets/banner.jpg" width="100%" alt="Đặng Phương Nam, AI engineer and researcher in Hanoi: RAG systems, small language models that run locally, and edge AI"></a>

**[Portfolio](https://zafkielportfoliov2.vercel.app/)** &nbsp;·&nbsp; **[CV](https://zafkielportfoliov2.vercel.app/cv.pdf)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/dangphuongnam2k5/)** &nbsp;·&nbsp; **[Email](mailto:dphuongthuy7@gmail.com)** &nbsp;·&nbsp; **[Facebook](https://www.facebook.com/koutarou.araki.942)**

I'm Nam, an AI student at FPT University, Hanoi (thesis defended, degree expected March 2027). I work on LLMs and AI agents, and I'm also drawn to edge devices and Green AI. I like building new ideas, especially when nobody is sure they will work.

I'm open to **AI engineering and research roles**.

## Research

**Conflict-Aware RAG Routing: Balancing Cost and Accuracy via Context Contradiction**<br>
IEEE IS'26 · first author · published · [IEEE Xplore](https://doi.org/10.1109/IS71416.2026.11727222) · [PDF](https://zafkielportfoliov2.vercel.app/paper_93.pdf)

**FinSTAR-Data: An Auditable, Leakage-Resistant Multimodal Data Engineering Pipeline for Quantitative Finance in Emerging Markets**<br>
IEEE COMNETSAT 2026 · co-first author · accepted · [PDF](https://zafkielportfoliov2.vercel.app/comnetsat_2026_finstar_data.pdf) · [Dataset](https://huggingface.co/datasets/4Bros/FinSTAR-HOSE48)

**Probabilistic Modeling of Stock Breakout Success during Consolidation Phases in the Vietnamese Equity Market**<br>
ICITDA 2026 · co-author · accepted · [PDF](https://zafkielportfoliov2.vercel.app/icitda_2026_stock_breakout.pdf)

I also reviewed for RIVF 2026 as a Technical Program Committee member.

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/RAG-Routing-Via-Context-Confliction/RAG_Router_Via_Context_Conflict"><img src="assets/rag-routing.jpg" width="100%" alt="Painted cover: three trains at a railway junction at dusk"></a>
      <br><b><a href="https://github.com/RAG-Routing-Via-Context-Confliction/RAG_Router_Via_Context_Conflict">Conflict-Aware RAG Routing</a></b><br>
      Sends each question to a local small model or an LLM API, depending on how much the retrieved passages contradict each other. About 35% fewer API calls while keeping 83–92% of the F1 of always calling the LLM.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/zafkielzz/OfficeSLM"><img src="assets/officeslm.jpg" width="100%" alt="Painted cover: a small robot clerk sorting a wall of drawers"></a>
      <br><b><a href="https://github.com/zafkielzz/OfficeSLM">OfficeSLM</a></b> · <a href="https://huggingface.co/zafkielz/OfficeSLM">models</a><br>
      Edit a spreadsheet by typing a request in Vietnamese. Small fine-tuned models, running on an ordinary office CPU. 233 of 250 sealed test requests fully right.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Lilkremxxxx/Finstar"><img src="assets/finstar.jpg" width="100%" alt="Painted cover: a robot writes a forecast and an owl checks it"></a>
      <br><b><a href="https://github.com/Lilkremxxxx/Finstar">FinSTAR</a></b> · <a href="https://finstar.pp.ua/app">live demo</a> · capstone, vice team lead<br>
      Forecasts for 48 Vietnamese stocks, explained in Vietnamese by a small LLM. 97.4% of 1,000 test explanations pass a 7-rule checker. Forecasting skill is not proven (test AUC 0.520), and we report it that way.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/VietSign-Edge-AI/VietSign-Edge-AI"><img src="assets/vietsign.jpg" width="100%" alt="Street photo with traffic signs detected and labelled by the app"></a>
      <br><b><a href="https://github.com/VietSign-Edge-AI/VietSign-Edge-AI">VietSign Edge AI</a></b> · team lead<br>
      Reads 48 classes of Vietnamese traffic signs on an Android phone, fully offline. Both models take 5.07 MB together: 82.3% mAP@0.5 for detection, about 89.6% Top-1 for classification after INT8.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/zafkielzz/glasspane-terminal"><img src="assets/glasspane.jpg" width="100%" alt="Screenshot of the Glasspane terminal over a green cafe wallpaper"></a>
      <br><b><a href="https://github.com/zafkielzz/glasspane-terminal">Glasspane</a></b><br>
      A Windows terminal with see-through panes over moving backgrounds. Drop in a picture or a video and it becomes a theme; the background reacts when a command fails or a long job ends.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/zafkielzz/Luc_Bat_Poem_Generator"><img src="assets/luc-bat.jpg" width="100%" alt="Painted cover: brush and ink stone by a river with floating lanterns"></a>
      <br><b><a href="https://github.com/zafkielzz/Luc_Bat_Poem_Generator">Lục Bát Poem Generator</a></b><br>
      Makes Qwen3-8B follow the strict syllable, tone and rhyme rules of Vietnamese lục bát verse while it writes. Valid poems went from 0 to 12 out of 12 held-out prompts.
    </td>
  </tr>
</table>

Also: [Lumi](https://zafkielportfoliov2.vercel.app/blog/lumi), a creature that lives in a 3D world by its own senses (in development) · [Vi-Habblaud](https://github.com/zafkielzz/Vi-Habblaud) (fork of [Habblaud](https://github.com/marmottajr/habblaud)) and [Agent Farm](https://github.com/zafkielzz/Agent-Farm), one Claude Code session managing other coding agents · [all projects](https://zafkielportfoliov2.vercel.app/projects)

## Tools I use

**Models** &nbsp; PyTorch, Hugging Face Transformers, QLoRA / PEFT, scikit-learn, LightGBM<br>
**LLM and RAG** &nbsp; hybrid retrieval (BM25 + dense), NLI cross-encoders, constrained decoding, llama.cpp<br>
**Vision and edge** &nbsp; YOLOv8, MobileNetV3, OpenCV, TFLite, distillation, pruning, INT8 QAT<br>
**Software** &nbsp; Python, TypeScript, Java, SQL, FastAPI, Spring Boot, React, PostgreSQL, Docker, Linux

---

<sub>Away from the screen: classical piano, Ghibli soundtracks and anime. The handle comes from Zafkiel, Kurumi Tokisaki's Emperor of Time in <i>Date A Live</i>. Wallpaper in the Glasspane screenshot: <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3268056062">Ghibli Coffee Shop</a>, Steam Workshop.</sub>
