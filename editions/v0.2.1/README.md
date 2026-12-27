# 九𪼇先生醫案（1898 年跋，臺灣國家圖書館 06120） / Jiu 𪼇 xian sheng yi an [Medical Case Records of Master Jiu 𪼇]: Transcription Dataset

**v0.2.1** · [GitHub 版本](https://github.com/poplolioi11/ncl-06120-jiu-xiansheng-yian/releases/tag/v0.2.1) · [前版 v0.2.0](https://doi.org/10.5281/zenodo.24443453) · [系列 DOI](https://doi.org/10.5281/zenodo.24442807) · [定點校記](ERRATA.md)

曲宸宇（Chu, Chen-Yu，GitHub 帳號 poplolioi11）整理。本版由 AI 在已知前讀與候選字的情況下，依原圖覆核 7 處，訂正 6 字。其餘 1 處暫留前讀，仍待核定。沿用前版轉錄範圍。未經真人校訂、專家審定或同儕審查，未量測準確率。

The AI reviewer examined 7 positions in the source images with prior readings and candidates visible, revising 6 characters. The errata identify 1 additional unresolved reading retained from the previous edition. The transcription scope is unchanged. No human verification, expert review, peer review or accuracy measurement has been conducted. See [the errata](ERRATA.md) for image links, decisions and any open questions. The file `corrections.json` preserves the earlier review as published in v0.2.0.

《九𪼇先生醫案》是臺灣國家圖書館藏晚清漢文醫案，原件以六個物理冊收藏。順列個別病者、症候、方條和跨頁複診，可供追查晚清醫案的記錄方式與照護歷程。末冊署光緒戊戌秋（1898），跋文可與館目所載謝元福互查。

This late Qing manuscript of individual case records is preserved in six physical bindings at the National Central Library, Taiwan. Entries record patients, symptoms, prescriptions, and subsequent visits, often across openings. The sixth binding concludes with a postface dated autumn 1898, attributed in the library catalogue to Xie Yuanfu.

同一129頁 PDF 覆蓋六冊，逐頁區分內外封、襯紙、病例欄、薄墨夾注及難辨字。

The 129 images cover all six bindings. The transcription indexes each opening, covers, endpapers, case columns and visible notes.

[館方書目 / Catalogue](https://catalog.digitalarchives.tw/item/00/08/67/7d.html) · [館方影像 / Source images](https://commons.wikimedia.org/wiki/File:NCL-06120_%E4%B9%9D%F0%AA%BC%87%E5%85%88%E7%94%9F%E9%86%AB%E6%A1%88.pdf)

## 前版 v0.2.0 的文字與覆核 / Text and review in v0.2.0

129幅逐幅回圖，按原圖與初錄核對並附訂正紀錄。採用 14 個可回圖的讀法調整。未做人類全文雙校、專家審定、同儕審查或準確率量測。按固定 PDF 與左右葉之欄定位，小字、藏印、書面缺損與疑讀保留分層。

All 129 images were reviewed. The revision documents 14 source-image-supported changes. Human full-text double proofreading, expert review, peer review and accuracy measurement were not performed. Fixed PDF positions and facing-leaf columns anchor the text. Small writing, seals, physical damage and uncertain readings are distinguished.

TXT 依幅、面與欄提供閱讀定位。JSON 和 TEI 採同一固定取文。「□」標難辨字，缺幅或不確定缺字處由頁面說明及疑義資料標示。完整提示、私有覆核過程與專用程式未隨附。前版 AI 模型路由與用量未知。

## 定位與讀法 / Locating a reading

依 transcription.json 的 pages → surfaces → units 查欄號 id、角色 role 及文字 text。頁面 locator 指向底本，provenance.json 保存原圖清冊。底圖的欄、頁面疑讀和版面記錄分見 units、uncertainty 及 visual_records。前版的統計沿用舊記法，這次新增的待核讀法另列於 errata.json。

transcription.txt 的圖面標頭及「校錄說明」供定位，各列以 Tab 字元分隔欄號和原文。transcription.tei.xml 以 ab 的 n 對應同一欄號。完整疑讀及附記請合讀 JSON。前版 corrections.json 仍按當時的稿本記錄，本版異動及未決讀法見 [errata.json](errata.json)。主檔的 date 是版本製備日期。本版使用 AI 定點回圖與程式比對，未公開完整工作流程。

Match a unit's JSON id to the first field of its TXT row or the n attribute of the corresponding TEI ab. Use the JSON files for uncertainty and provenance. The TEI file represents the transcribed text. The validation report covers file structure and consistency only.

## 引用與訂正 / Citation and corrections

曲宸宇（Chu, Chen-Yu）整理。引用請參考 [CITATION.cff](CITATION.cff)。訂正請附原圖及欄位，使用 [Issues](https://github.com/poplolioi11/ncl-06120-jiu-xiansheng-yian/issues)。權利見 [LICENSE.md](LICENSE.md)。
