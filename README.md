# brogkt — مختبر التجارب 🧪

مستودع واحد يجمع تجارب ومشاريع صغيرة كثيرة. كل تجربة في مجلد مستقل.

## الهيكل

```
brogkt/
├── experiments/
│   ├── 001-اسم-التجربة/
│   │   └── README.md
│   └── ...
└── README.md
```

## إضافة تجربة جديدة

1. أنشئ مجلدًا جديدًا داخل `experiments/` باسم مرقّم، مثل `002-todo-app`.
2. ضع فيه ملف `README.md` قصير: الفكرة، طريقة التشغيل، الحالة.
3. ارفع التغييرات:

```powershell
git add .
git commit -m "Add experiment 002-todo-app"
git push
```

## قائمة التجارب

| # | الاسم | الوصف | الحالة |
|---|-------|-------|--------|
| 000 | [template](experiments/000-template) | قالب لبدء تجربة جديدة | — |
| — | [StreamAudioCore](experiments/StreamAudioCore) | submodule من [aasanea/StreamAudioCore-](https://github.com/aasanea/StreamAudioCore-) | خارجي |

> بعد استنساخ المستودع، اجلب الـ submodules بـ: `git submodule update --init`
