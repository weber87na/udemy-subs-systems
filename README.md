# Udemy 繁中字幕：C 語言／系統／Linux／工具

本repo保存課程的繁中／英文固定雙語字幕資料，外掛：[udemy-translater2](https://github.com/weber87na/udemy-translater2)。

在外掛「字幕管理」加入 `weber87na/udemy-subs-systems`，選課下載；或下載下列單門課字幕包ZIP後匯入。VTT另在對應Release提供，不需要下載整個repo。

| 課程 | 影片 | 字幕句組 | 安裝 |
|---|---:|---:|---|
| [Git with Visual Studio Code](courses/3559743/) | 17 | 723 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-3559743-v1.0.0/course-3559743-zh-Hant-v1.0.0.zip) |
| [{ C } Digital Image Processing From Ground Up™](courses/2006382/) | 58 | 5115 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-2006382-v1.0.0/course-2006382-zh-Hant-v1.0.0.zip) |
| [{ C Language } Deep Learning From Ground Up™](courses/2665668/) | 51 | 4515 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-2665668-v1.0.0/course-2665668-zh-Hant-v1.0.0.zip) |
| [Digital Signal Processing  (DSP)  From Ground Up™ in  C](courses/1446232/) | 91 | 6254 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-1446232-v1.0.0/course-1446232-zh-Hant-v1.0.0.zip) |
| [Prep for the LPIC-1 Exam 101-500: Linux System Administrator](courses/3811642/) | 102 | 8130 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-3811642-v1.0.0/course-3811642-zh-Hant-v1.0.0.zip) |
| [Linux for Network Engineers: Practical Linux with GNS3](courses/1363378/) | 119 | 8870 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-1363378-v1.0.0/course-1363378-zh-Hant-v1.0.0.zip) |
| [Developing a C Compiler From Scratch - Module 1](courses/4868846/) | 102 | 10496 | [字幕包](https://github.com/weber87na/udemy-subs-systems/releases/download/course-4868846-v1.0.0/course-4868846-zh-Hant-v1.0.0.zip) |

來源JSON位於courses/<courseId>/lectures，course.json記錄各檔SHA256與全課完整性。ZIP是Releases資產，不納入Git。

## 驗證與更新

需要Node.js 18以上，沒有額外相依套件。驗證：`node tools/verify.mjs`。翻譯保留原課程敘述與版本；若有校譯註記，位於該課review檔。

1. 修改對應courses/<courseId>/lectures中的JSON，保留課程與講座ID、sourceHash與時間軸；目錄變動時同步調整course.json的lectures。
2. 提升courses/<courseId>/course.json的version（例如1.0.0改為1.0.1）。已發佈版本不可替換內容。
3. 執行 `node tools/package-course.mjs --course <courseId> --out artifacts`。工具會重算各檔hash與全課數量、更新course.json、catalog.json與本目錄，並產生單課runtime/VTT兩個ZIP及release JSON。
4. 再執行 `node tools/verify.mjs`，提交來源JSON與更新後的目錄。將artifacts中的兩個ZIP附加到release JSON指定tag的GitHub Release；ZIP不要提交Git。
