# Happy New Year 2027

一场只持续跨年前后的代码快闪。

不用到场，不用报名。Fork 这个仓库，留下一句关于 **Happy New Year 2027** 的话，再向这里提交一个 Pull Request。人来了，字留下，然后各自去过年。

## 这是什么

快闪的规矩很简单：约定一个时刻，一群人同时出现，做完同一件事，再散开。

这一次，出现的地方是 GitHub。做的事只有一件：提交一个和 **Happy New Year 2027** 有关的 PR。

仓库的 README 以这句话为题。你的 PR 也必须围着这句话。

## 时间

- 面向所有人开放提交：2026 年 12 月 31 日晚上，跨年前后。
- 第一个 PR 约定在 **2026 年 12 月 31 日 23:59:50**（北京时间）提交，并由作者自动合并。
- 在那之前，这个仓库保持为空场：还没有人的新年 PR。

## 谁可以参加

所有人。

你可以写一句祝福、一小段跨年心情、一首很短的诗、一张用字符拼出来的烟花，或者一个只为这一秒存在的小文件。语言不限。形式不限。

唯一的限制是主题。

## 规则

1. 每个 PR 都必须关于 **Happy New Year 2027**。
2. 这句话需要出现在 PR 标题、PR 说明，或这次改动的文件里。大小写不限。
3. 所有人都可以提交 PR。只有和 **Happy New Year 2027** 相符的 PR，才会被主动合并。不相符的一律不准合并。
4. 不要改掉 README 的主题，不要提交广告、无关代码、密钥或别人的隐私。
5. 一个人可以提交不止一个 PR，但每一个都要自己站得住，并且仍然关于这句话。
6. 合并只看主题是否符合，不看谁先到、谁的文件更大。

仓库会自动检查这一点。检查名为 `theme`。检查不通过的 PR 不能合并进 `main`。

## 怎么参加

1. Fork [moose-lab/happy-new-year-2027](https://github.com/moose-lab/happy-new-year-2027)。
2. 新建一个分支，加上你的文件。建议放在 `greetings/` 下，文件名用你的 GitHub 用户名，例如 `greetings/your-name.md`。
3. 文件里写上 **Happy New Year 2027**，再写你想留下的那一句。
4. 向本仓库的 `main` 发起 Pull Request。标题里也写上这句话，例如：`Happy New Year 2027 from your-name`。
5. 等 `theme` 检查通过。通过之后，符合主题的 PR 才会被合并。

```bash
git clone https://github.com/<you>/happy-new-year-2027.git
cd happy-new-year-2027
git checkout -b happy-new-year-2027
mkdir -p greetings
printf 'Happy New Year 2027\n' > greetings/<you>.md
git add greetings/<you>.md
git commit -m "Happy New Year 2027"
git push origin happy-new-year-2027
```

然后在 GitHub 上打开 Pull Request，目标仓库选 `moose-lab/happy-new-year-2027`，目标分支选 `main`。

## 可以留下什么

- 一句祝福：Happy New Year 2027
- 给明年的自己的一句话
- 用你的语言写的新年快乐
- 一段只在跨年这一分钟成立的文字

不要留下和新年无关的东西。快闪结束以后，这个仓库应该看起来像一群人同时说过同一句话。

## 有趣的点

- 第一个 PR 卡在 23:59:50。新年还差 10 秒，第一句话先落地。
- 每个人的文件可以很小。快闪不比谁写得长，比的是这一刻有没有出现。
- 合并后的历史会按时间排成一列。后来的人打开仓库，能看到跨年前后谁来过。
- 不符合主题的 PR 可以提交，但不会被合并。门是开的，规则也是硬的。

---

Happy New Year 2027
