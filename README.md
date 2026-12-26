# LAB 28 — مختبر هندسة الصوتيات والتحكم بالضوضاء | Acoustics Engineering & Noise Control Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-acoustics-noise/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-acoustics-noise
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR، `?lang=ar|en`) بحسابات حقيقية لحظية ولوحة تحكم بـ14 مؤشراً حياً وسجل أحداث، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية والأسئلة العامة عبر خدمة صابونة. كل نموذج مبسط موسوم صراحة وحدوده موثقة داخل الصفحة وفي `docs/REFERENCES.md` و`docs/MODEL_LIMITS.md` — العيّنة الاصطناعية موسومة. **تعليمي فقط: ليس تصميماً صوتياً معتمداً ولا تقييم امتثال ضوضاء ولا نصيحة طبية، ولا بديلاً عن قياس حقيقي بمعدات معايرة.**

An interactive bilingual (Arabic RTL / English LTR, `?lang=ar|en`) university lab with real live calculations, a 14-indicator live dashboard with event log, and an in-page Sabouna AI assistant that answers locally from your live data and sends general questions to the Sabouna service. Every simplified model is explicitly labelled with documented limits in the page and in `docs/REFERENCES.md` and `docs/MODEL_LIMITS.md` — the synthetic sample is labelled. **Educational only: not certified acoustic design, noise-compliance assessment or medical advice, and no substitute for real measurement with calibrated equipment.**

## الوحدات | Modules

1. **أساسيات الصوت وSPL | Sound basics & SPL** — c=331.3·√(1+T/273.15)، λ وT، SPL من الضغط (20 µPa)، شدة وقدرة Lw بمجال حر موسوم مع حد الاتساق 10·log10(400/(ρc))، توهين مسافة تربيع عكسي + امتصاص جوي تقريبي موسوم، جمع مصادر لوغاريتمي، ترجيح A تقريبي موسوم (≈0 dB عند 1000 Hz). Speed of sound, wavelength/period, SPL, labelled free-field Lw with consistency term 10·log10(400/(ρc)), inverse-square + labelled approx. air absorption, log source sum, labelled approx. A-weighting.
2. **صوتيات الغرفة | Room acoustics** — حجم ومساحات، RT60 سابين وآيرينغ، متوسط مسار حر، مسافة حرجة تقريبية موسومة، تردد شرودر تقريبي موسوم، أنماط محورية/مماسية/مائلة (nx,ny,nz≤3) مرتبة بجدول ورسم. Sabine/Eyring RT60, critical distance, Schroeder frequency, sorted room modes.
3. **الامتصاص والمواد | Absorption & materials** — إعدادات α نموذجية موسومة 125–4000 Hz لأرضية/سقف/جدران/لوح، A وRT60 لكل نطاق، NRC محسوب (متوسط 250–2000 مقرب 0.05)، امتصاص ومساحة لوح مطلوبان لهدف RT60. Labelled typical α presets, per-band A/RT60, computed NRC, required added absorption.
4. **التحكم بالضوضاء | Noise control** — فقد نقل قانون كتلة تقريبي موسوم، مركّب جدار+نافذة بترجيح τ، فقد إدخال قبل/بعد، حاجز مايكاوا تقريبي موسوم بعدد فرينل موقّع بخط الرؤية (عند/أسفل خط الرؤية الفقد ≈0؛ فوق ~20–25 dB غير واقعي، تقريب بلا سقف)، هيلمهولتز بتصحيح طرفي تقريبي، ربع موجة، غرفة توسع بمنحنى. Labelled mass law, composite TL, signed line-of-sight Maekawa barrier (≈0 at/below line of sight; above ~20–25 dB unrealistic, uncapped approximation), Helmholtz, quarter-wave, expansion chamber.
5. **السمع والتعرض | Hearing & exposure** — Leq بمتوسط طاقة وTWA8 بطاقة متساوية (بأسلوب NIOSH) من 3 مقاطع، جرعة NIOSH (3 dB/85) وOSHA (5 dB/90) موسومتان بعتبة تكامل 80 dBA (المقاطع دون 80 مستبعدة من الجرعة؛ Leq/TWA بلا عتبة)، جدول زمن مسموح يبدأ عند العتبة، واقي مخفّض max(0,(NRR−7)/2) تقريبي موسوم. Energy Leq / equal-energy (NIOSH-style) TWA8, labelled NIOSH/OSHA dose with 80 dBA integration threshold (segments below 80 excluded from dose; Leq/TWA unthresholded), allowable-time table starting at the threshold, derated protection max(0,(NRR−7)/2).
6. **طيف CSV | CSV spectrum** (طيف عام، ليس نطاقات أوكتاف فقط | general spectrum, not octave-band only) — freq_hz,level_db بتحقق صارم (أعداد عشرية/علمية فقط، منتهٍ ضمن نطاق، بلا تكرار، اقتباس سليم، عمودان، ترويسة كأول صف غير فارغ فقط، حد 20000 صف و5 MB رفعاً ولصقاً): كلي لوغاريتمي، مرجّح A تقريبي، نطاق ذروة، مركز طيفي، عيّنة اصطناعية موسومة وزر مسح. بيانات CSV الخام تبقى على جهازك، وإجابات صابونة المحلية الحاملة مجاميع حية لا تُرسل في سجل المحادثة. Strict validation (decimal/scientific numerals only, header only as first non-empty row, 20000-row and 5 MB upload/paste limits); raw CSV stays on your device.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ بلوحة التحكم: 14 مؤشراً حياً. Open the preview and start at the dashboard: 14 live indicators.
2. غيّر أي مدخل فتتحدث النتائج والرسوم والتحذيرات فوراً. Change any input; results, plots and warnings update instantly.
3. جرّب رفع ᾱ لتقصير RT60، وكبّر النافذة لرؤية انهيار فقد النقل المركّب، وارفع ارتفاع الحاجز لزيادة فقد الحيود. Try raising ᾱ to shorten RT60, enlarging the window to see composite TL collapse, and raising the barrier for more diffraction loss.
4. في CSV الصق طيفك بعمودين `freq_hz,level_db` ثم اضغط زر «حلّل الطيف» (Analyse)، أو ارفع ملفاً فيُحلَّل تلقائياً (حد 5 MB)، أو جرّب العيّنة الاصطناعية الموسومة. Paste your two-column `freq_hz,level_db` spectrum then press the Analyse spectrum button, or upload a file for automatic analysis (5 MB limit), or try the labelled synthetic sample.
5. صدّر CSV/JSON (منظّف من حقن الصيغ، بعلم `valid` موثق)، واسأل صابونة AI من الزر الأحمر. Export CSV/JSON (formula-injection sanitised, documented `valid` flag), and ask Sabouna AI from the red button.
6. بدّل اللغة عربي/English أو استخدم `?lang=en`. Switch Arabic/English or use `?lang=en`.

## حدود المدخلات | Input caps (summary)

- أساسيات: T في (−273.15,200] °C، f في [0.1,10⁶] Hz، p في [10⁻⁹,10⁵] Pa، r1/r2 في [0.01,10⁵] m، امتصاص جوي [0,1] dB/m، مصادر [−50,250] dB. Basics: T (−273.15,200] °C, f [0.1,1e6] Hz, p [1e-9,1e5] Pa, r1/r2 [0.01,1e5] m, air absorption [0,1] dB/m, sources [−50,250] dB.
- غرفة: أبعاد [0.01,200] m، ᾱ في (0,1)، Q في (0,100]. مواد: ألواح [0,100000] m²، هدف RT60 في (0,30] s (تحذير إن تجاوزت المساحة المطلوبة/المركّبة مساحة أسطح الغرفة). Room: dimensions [0.01,200] m, ᾱ (0,1), Q (0,100]. Materials: panels [0,100000] m², RT60 target (0,30] s (warning if required/installed panel area exceeds total room surface).
- تحكم: f في (0,10⁵] Hz، كتلة سطحية (0,10⁵] kg/m²، مساحات ≥0 بمجموع >0، TL نافذة [−20,120] dB (تحذير عند السالب)، مستويات [−50,250] dB، مسافتا حاجز >0 وارتفاعات ≥0. Control: f (0,1e5] Hz, surface mass (0,1e5] kg/m², areas ≥0 with positive sum, window TL [−20,120] dB (negative warned), levels [−50,250] dB, barrier distances >0, heights ≥0.
- سمع: مستويات [−50,200] dBA، مدد [0,24] h لكل مقطع (تحذير إن تجاوز المجموع 24 h)، NRR في [0,60] dB، تخفيف الواقي max(0,(NRR−7)/2). Hearing: levels [−50,200] dBA, durations [0,24] h each (warning if total >24 h), NRR [0,60] dB, derating max(0,(NRR−7)/2).
- CSV: تردد [1,100000] Hz، مستوى [−50,200] dB، ≤20000 صف، ≤5 MB رفعاً ولصقاً؛ بعد اللصق اضغط «حلّل الطيف». CSV: frequency [1,100000] Hz, level [−50,200] dB, ≤20000 rows, ≤5 MB upload/paste; after pasting press Analyse spectrum.

## تعريف `valid` | Export `valid` definition

`valid=true` فقط عندما تكون كل المدخلات الأساسية في الأقسام 1–5 صالحة فيزيائياً وبلا فيض مشتق، وبيانات CSV إن حُلّلت صالحة (رفض CSV يجعلها false). العيّنة الاصطناعية والنماذج المبسطة الموسومة تُعلَّم منفصلاً (`syntheticSample`, `labelledSimplifiedModels`) ولا تبطل وحدها.

`valid=true` only when all core inputs in sections 1–5 are physically valid with no derived overflow, and analysed CSV data (if any) is valid (a rejected CSV makes it false). The synthetic sample and labelled simplified models are flagged separately (`syntheticSample`, `labelledSimplifiedModels`) and do not by themselves invalidate.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see `LICENSE`. المراجع وحدود النموذج | References & model limits: `docs/REFERENCES.md`, `docs/MODEL_LIMITS.md`.
