# LexVoice 3.2.1

## Changes

### New

- DeepSeek can now be chosen for live transcription, post-meeting transcription and audio import.

### Fixed

- A meeting whose transcription had finished could still show "Transcription incomplete", which blocked note organization. LexVoice now decides from the transcript that was actually saved. Meetings stuck this way return to "ready to organize" the next time you open Obsidian.
- Retrying a failed organization step sometimes sent nothing and failed again in the same place. Retry now sends a new request for the part that failed. Parts that already finished are kept.
- Some models spend their whole output limit on reasoning and return no text. LexVoice used to report only that a part needed a retry. It now tries once more with a larger limit. If that also returns nothing, the task shows "Output limit reached" and tells you to turn off reasoning with your provider or use another model.
- Using Retry, Stop or Cancel in Tasks while a meeting was still recording could stop its live transcription and skip organization afterwards. Those actions no longer affect a recording in progress.
- When the audio input dropped during recording, the panel showed "paused" while audio kept being written, so the timeline and the file no longer matched. Recording now really pauses.
- Segment times followed the computer clock and could run a few seconds past the audio on long recordings, which made later re-transcription refuse the last segment. Times now follow the length of the audio itself.
- A segment longer than the transcription service accepts could be retried again and again and always failed. LexVoice now checks before sending, does not submit it, and offers "New task" on the card.
- When a request to the model timed out after it had been sent, it could be sent again automatically, and the model may have charged for both. LexVoice no longer resends it. The task shows "Request outcome unconfirmed" and waits for you to select Retry.
- After a prompt or template update, finished notes could appear as "to organize" and "Open note" on the card did nothing. Finished notes now stay finished and open normally.

### Other

- The reasoning row in the sidebar settings now shows "Set by provider" when the current model does not let LexVoice turn reasoning off.
- The diagnostic log records, for each model request, how long it took, why it ended and how many tokens were used, and adds one summary per meeting. It still contains no API keys and no meeting text.

---

## 中文说明

### 新增

- 会中转写、会后转写和音频导入都可以选 DeepSeek。

### 修复

- 转写明明已经全部完成，任务却提示「语音转写未完成」，纪要整理被挡住。现在按实际保存下来的转写判断。之前卡在这里的会议，重新打开 Obsidian 后会回到「待整理」。
- 纪要整理失败后点重试，有时并没有重新请求，停在同一处再次失败。现在重试会对失败的那部分重新发请求，已经完成的部分保留。
- 有些模型会把输出额度全用在思考上，一个字的正文都不返回。以前只提示某一部分需要重试。现在会先加大额度再试一次；还是没有正文，任务会显示「输出达到上限」，并提示去服务商处关闭思考或换一个模型。
- 录音还在进行时，在任务中心点这场会的重试、停止或取消，可能让实时转写停掉，录完也不整理。现在这些操作不影响正在进行的录音。
- 录音中途输入设备断开时，界面显示已暂停，音频却还在继续写，时间线和文件对不上。现在录音会真正暂停。
- 片段时间原来按电脑时钟算，长录音可能比音频多出几秒，之后补转写时最后一段会被拒绝。现在按音频本身的长度算。
- 超过转写服务时长上限的片段，原来可以一直点重试，每次都失败。现在提交前先检查，不发出请求，任务卡上给出「新建任务」。
- 请求发出后才超时的，原来可能自动再发一次，模型也许两次都计了费。现在不自动重发，任务显示「请求结果未确认」，由你决定是否重试。
- 提示词或模板更新后，已经整理完的纪要会显示成「待整理」，任务卡上的「打开笔记」也没有反应。现在已完成的纪要保持已完成，可以正常打开。

### 其他

- 当前模型不允许在 LexVoice 里关闭思考时，侧栏设置的「思考」一行会显示「由服务商控制」。
- 诊断日志会记下每次模型请求用了多久、为什么结束、用量是多少，每场会另有一条汇总。日志里仍然没有密钥和会议内容。
