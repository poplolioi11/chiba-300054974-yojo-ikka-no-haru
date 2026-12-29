# 《養生一家春》（百瀬養中，文政十三年再刻，千葉大學附屬圖書館亥鼻分館，國書 300054974） / Yōjō ikka no haru — Health and Everyday Life in Edo Japan (1830 Recut Edition, Chiba 74206)

《養生一家春》是百瀬養中所著的日本養生讀物。千葉大學藏本 74206 題「文政庚寅春再刻」（1830），以飲食、勞逸和日常起居談養生，卷末附跋、詩歌及刊記。高田立節在跋文中記下將兩卷合刻為一卷的經過。漢字旁常有平假名注音，部分詞語左側另有片假名釋讀，可用於研究江戶後期醫學知識的傳播與讀者。

一冊 26 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Yōjō ikka no haru by Momose Yōchū discusses health in everyday life through food, work and rest. Chiba University Library copy 74206 identifies itself as a recut edition of spring 1830. The postscript describes how two textual divisions were combined for the reprint. Verse and a colophon follow. Hiragana glosses and additional katakana beside selected terms shed light on how readers approached medical vocabulary in late Edo Japan.

All 26 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054974-yojo-ikka-no-haru/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054974) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054974/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054974-yojo-ikka-no-haru)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

書名見 002 的題簽和 003 的見返。文政庚寅春（1830）是再刻紀年。原文中的文化年號另按所在欄抄錄。由 003 左面開始讀，先右頁後左頁，欄序自右向左。跋文 022R06 自述將兩卷合成一卷，023 有五首題詠。010L10 的「しるす」靠近左界。011、020 的右面不取透背。024 和 025 同攝一面刊記，逐欄檔各存一份，連讀版只取 024。025 的折背和朱印位置可查[版面附記](marks.tsv)。

漢字旁的小訓接在大字後面，草假名轉寫為通行假名。以 004L01 的「御」為例，校讀時可對照右側平假名和左側片假名。006R05 的兩行夾註則各有小訓。兩者都用〔右｜左〕表示原來位置，不能一律當作同字的兩種讀音。[雙行與雙側小字索引](paired-notes.tsv) 列出本版實際分隔的片段，含欄號、括號在欄內的起訖位置及圖像連結。位置同 small-text.tsv。

画像024と025は同じ刊記を写しています。通読用本文では一度だけ載せました。左右の訓と割注は原本の位置を区別して記録しました。

Frame 003 dates the recutting. For the earlier dates in the text, consult the individual columns. At 004L01 compare the small kana written on either side of 御. At 006R05 the same vertical bar separates two lines of a longer note with glosses inside. The paired-notes.tsv index lists explicit divisions at their own nesting level, with offsets as in small-text.tsv. These are layout observations. They do not imply alternative pronunciations. Cursive kana are transcribed in conventional kana forms. Both photographs of the colophon are retained by column. The reading edition uses 024 only.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3044 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 201 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 153 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054974-yojo-ikka-no-haru/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依原圖逐幅、分面、分欄記錄。草體假名用通行假名轉寫。右訓與左註並列時用直線分隔。附題簽、刊記及雙面小訓的定位說明。兩次拍攝的刊記均存，連讀時只取一次。透背不另錄為正面文字。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows frame, side and column. Cursive kana are transcribed in standard kana forms. A vertical bar distinguishes paired right and left glosses. The guide locates the cover title, colophon and examples of glosses. Both views of the colophon are documented, with one retained for continuous reading. Show-through is excluded.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10584，函號 74206。題簽有「再刻」，見返及刊記相應。文中的文化元年是敘事紀年。僅據本冊影像所見，未附原圖。僅供歷史研究。第 022 幅右六記合卷，024、025 同一刊記重拍。草假名、題詠及特別細小的訓仍有疑讀。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10584, shelf number 74206. The cover label, title page and colophon identify the recutting. The earlier date Bunka 1 occurs in the narrative. Source images are not redistributed. For historical research only. See 022R06 for the reprint. Frames 024 and 025 show the same colophon. Some cursive kana, verse and fine glosses remain uncertain.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《養生一家春》（百瀬養中，文政十三年再刻，千葉大學附屬圖書館亥鼻分館，國書 300054974） / Yōjō ikka no haru — Health and Everyday Life in Edo Japan (1830 Recut Edition, Chiba 74206)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054974-yojo-ikka-no-haru/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054974-yojo-ikka-no-haru/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
