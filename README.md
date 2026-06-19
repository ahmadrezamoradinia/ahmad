//@version=6
indicator("📊 اسحاق تریدر (نسخه نهایی)", overlay=true)

// ==================== تنظیمات ====================
group1 = "🔘 تنظیمات اصلی"
marketType   = input.string("خودکار", "نوع بازار", options=["خودکار", "کریپتو", "فارکس"], group=group1, inline="row1")
signalMode   = input.string("استاندارد", "حالت سیگنال", options=["استاندارد", "تهاجمی", "محافظه‌کارانه"], group=group1, inline="row1")

group2 = "🔵 مدیریت سرمایه"
initialCapital   = input.float(200, "سرمایه اولیه (دلار)", step=10, group=group2, inline="row2")
maxMarginPercent = input.float(100, "حداکثر مارجین (%)", minval=1, maxval=500, step=5, group=group2, inline="row2")
useCompound      = input.bool(false, "🔁 استفاده از سود مرکب (ریسک پویا)", group=group2)

group3 = "🔴 مدیریت ریسک"
leverage  = input.float(1, "اهرم", minval=1, maxval=1000, step=1, group=group3, inline="row3")
riskPercent = input.float(1, "ریسک هر معامله (%)", minval=0.1, maxval=100, step=0.5, group=group3, inline="row3")

group4 = "🟢 تنظیمات ورود"
entryPercent     = input.float(50, "درصد ورود", minval=1, maxval=100, step=1, group=group4, inline="row4") / 100
enableMarginFilter = input.bool(true, "فیلتر مارجین", group=group4, inline="row4")

group5 = "🟠 جابجایی حدها"
tpAdjustPercent = input.float(0, "جابجایی حد سود (%)", minval=-50, maxval=50, step=1, group=group5, inline="row5")
slAdjustPercent = input.float(0, "جابجایی حد ضرر (%)", minval=-50, maxval=50, step=1, group=group5, inline="row5")

group6 = "📐 نسبت ریسک به ریوارد"
riskPart   = input.int(1, "عدد ریسک", minval=1, step=1, group=group6)
rewardPart = input.int(1, "عدد ریوارد", minval=1, step=1, group=group6)

group7 = "⏱️ زمان‌بندی"
signalExpiryBars = input.int(6, "انقضای سیگنال (کندل)", minval=1, group=group7)
tradeExpiryBars  = input.int(10, "انقضای معامله (کندل)", minval=1, group=group7)

group8 = "🎨 نمایش"
labelOffsetPercent = input.float(0.02, "فاصله علامت (%)", minval=0.01, maxval=10, step=0.01, group=group8) / 100
showSignalTable    = input.bool(true, "🔹 نمایش جدول سیگنال فعلی", group=group8)
showPeriodTable    = input.bool(true, "🔹 جدول آمار بازه‌ها (دوره‌ای)", group=group8)
showCompoundTable  = input.bool(false, "🔹 جدول سود مرکب", group=group8)
showHistoryTable   = input.bool(false, "🔹 تاریخچه سیگنال‌ها", group=group8)
showHourlyAnalysis = input.bool(false, "🔹 جدول تحلیل ساعتی (حرفه‌ای)", group=group8)
showCustomTable    = input.bool(false, "🔹 جدول تحلیل سفارشی (ساعتی)", group=group8)

group9 = "⚙️ رفتار سیگنال"
replacePending = input.bool(true, "جایگزینی سیگنال معلق با سیگنال جدید", group=group9)

groupCustom = "📅 تنظیمات تحلیل سفارشی"
startDateTime = input.time(timestamp("2026-01-01"), "تاریخ شروع", group=groupCustom)
endDateTime   = input.time(timestamp("2026-12-31"), "تاریخ پایان", group=groupCustom)

riskRewardRatio = rewardPart / riskPart

// ==================== متغیرهای سراسری ====================
var float   currentEquity = initialCapital
var float   baseRiskAmount = initialCapital * riskPercent / 100
var float   lastEntry = na
var float   lastSL = na
var float   lastTP = na
var float   lastMargin = 0.0
var float   lastPosSize = 0.0
var int     lastDir = 0
var int     signalMotherBar = -1
var bool    pendingEntry = false
var float   queuedEntry = na
var float   queuedSL = na
var float   queuedTP = na
var float   queuedMargin = 0.0
var float   queuedPosSize = 0.0
var int     queuedDir = 0
var int     queuedMotherBar = -1

var bool    inTrade = false
var float   tradeEntry = na
var float   tradeSL = na
var float   tradeTP = na
var float   tradePnL = 0.0
var float   tradeMarginValue = 0.0
var int     tradeDir = 0
var int     tradeStartBar = -1
var int     tradeMotherBar = -1

var array<line>  signalLines = array.new<line>()
var array<label> signalLabels = array.new<label>()
var array<line>  openTradeLines = array.new<line>()
var label        motherLabel = na

// آرایه‌های تاریخچه
var array<int>   tradeMotherBars = array.new<int>()
var array<float> tradeEntriesArr = array.new<float>()
var array<float> tradeSLsArr     = array.new<float>()
var array<float> tradeTPsArr     = array.new<float>()
var array<int>   tradeDirsArr    = array.new<int>()
var array<int>   tradeExitBarsArr = array.new<int>()
var array<int>   tradeEntryOffsets = array.new<int>()
var array<float> tradeMarginsArr   = array.new<float>()
var array<float> tradePnLArr       = array.new<float>()

var array<float> tradeExitPrices    = array.new<float>()
var array<int>   tradeResults       = array.new<int>()
var array<int>   tradeEndBarIndexes = array.new<int>()
var array<float> tradePnLDollar     = array.new<float>()
var array<float> tradeMargins       = array.new<float>()
var array<float> tradePositionSizes = array.new<float>()
var array<int>   tradeEndTimes      = array.new<int>()
var array<int>   tradeEntryTimes    = array.new<int>()

var array<int>   expiredSignalTimes = array.new<int>()
var array<int>   expiredSignalBars  = array.new<int>()
var array<float> expiredSignalEntries = array.new<float>()
var array<float> expiredSignalSLs    = array.new<float>()
var array<float> expiredSignalTPs    = array.new<float>()
var array<float> expiredSignalMargins = array.new<float>()
var array<int>   expiredSignalDir    = array.new<int>()
var array<int>   expiredHitTP        = array.new<int>()
var array<int>   expiredHitBar       = array.new<int>()

var array<label> historyLabels = array.new<label>()

var array<int>   histSignalTimes   = array.new<int>()
var array<int>   histSignalDirs    = array.new<int>()
var array<float> histSignalEntries = array.new<float>()
var array<float> histSignalSLs     = array.new<float>()
var array<float> histSignalTPs     = array.new<float>()
var array<int>   histSignalStatus  = array.new<int>()

var int lastAlertBar = -1

// ==================== توابع کمکی ====================
calcMargin(entry, stop, direction, lev, riskDollar, mkt, mode) =>
    float riskPerUnit = math.abs(entry - stop)
    if riskPerUnit <= 0
        0.0
    else
        float posSize = riskDollar / riskPerUnit
        float margin = (posSize * entry) / lev
        if margin < 0.01
            margin := 0.01
        string market = mkt
        if market == "خودکار"
            // تشخیص بهتر بازار کریپتو
            string base = syminfo.basecurrency
            string quote = syminfo.currency
            string cryptoList = "BTC,ETH,USDT,BUSD,USDC,XRP,ADA,DOT,SOL,DOGE,AVAX,MATIC"
            bool isCrypto = str.contains(cryptoList, base) or str.contains(cryptoList, quote)
            market := isCrypto ? "کریپتو" : "فارکس"
        float mult = (market == "کریپتو") ? 1.2 : 1.0
        float modeMult = (mode == "تهاجمی") ? 0.8 : (mode == "محافظه‌کارانه") ? 1.3 : 1.0
        margin * mult * modeMult

drawPendingLines(motherBar, entry, sl, tp, dir)=>
    line l_entry = line.new(motherBar, entry, bar_index, entry, extend=extend.right, color=color.blue, style=line.style_solid, width=2)
    line l_sl    = line.new(motherBar, sl,    bar_index, sl,    extend=extend.right, color=color.red, style=line.style_solid, width=2)
    line l_tp    = line.new(motherBar, tp,    bar_index, tp,    extend=extend.right, color=color.green, style=line.style_solid, width=2)
    array.push(signalLines, l_entry)
    array.push(signalLines, l_sl)
    array.push(signalLines, l_tp)
    int off = 12
    label l_entryLabel = label.new(bar_index + off, entry, "E " + str.tostring(entry, "#.##"), color=color.blue, textcolor=color.white, style=label.style_label_center, size=size.small)
    label l_slLabel    = label.new(bar_index + off, sl,    "SL " + str.tostring(sl, "#.##"), color=color.red, textcolor=color.white, style=label.style_label_center, size=size.small)
    label l_tpLabel    = label.new(bar_index + off, tp,    "TP " + str.tostring(tp, "#.##"), color=color.green, textcolor=color.white, style=label.style_label_center, size=size.small)
    array.push(signalLabels, l_entryLabel)
    array.push(signalLabels, l_slLabel)
    array.push(signalLabels, l_tpLabel)

clearPendingLines() =>
    for line in signalLines
        line.delete(line)
    array.clear(signalLines)
    for label in signalLabels
        label.delete(label)
    array.clear(signalLabels)

updateOpenTradeLines() =>
    for line in openTradeLines
        line.delete(line)
    array.clear(openTradeLines)
    if not na(tradeEntry) and tradeMotherBar != -1
        line l_entry = line.new(tradeMotherBar, tradeEntry, bar_index, tradeEntry, extend=extend.none, color=color.blue, style=line.style_solid, width=2)
        line l_sl    = line.new(tradeMotherBar, tradeSL,    bar_index, tradeSL,    extend=extend.none, color=color.red, style=line.style_solid, width=2)
        line l_tp    = line.new(tradeMotherBar, tradeTP,    bar_index, tradeTP,    extend=extend.none, color=color.green, style=line.style_solid, width=2)
        array.push(openTradeLines, l_entry)
        array.push(openTradeLines, l_sl)
        array.push(openTradeLines, l_tp)

drawHistoricalTradeLines(motherBar, exitBar, entry, sl, tp, dir) =>
    line.new(motherBar, entry, exitBar, entry, extend=extend.none, color=color.blue, style=line.style_solid, width=2)
    line.new(motherBar, sl,    exitBar, sl,    extend=extend.none, color=color.red, style=line.style_solid, width=2)
    line.new(motherBar, tp,    exitBar, tp,    extend=extend.none, color=color.green, style=line.style_solid, width=2)

getMinutesPerCandle() =>
    float m = 1.0
    string tf = timeframe.period
    if timeframe.isseconds
        m := timeframe.multiplier / 60.0
    else if timeframe.isminutes
        m := timeframe.multiplier
    else if timeframe.isdaily
        m := 1440.0
    else if timeframe.isweekly
        m := 10080.0
    else if timeframe.ismonthly
        m := 43200.0
    else if str.contains(tf, "H")
        string hs = str.substring(tf, 0, str.length(tf) - 1)
        float hn = str.length(hs) > 0 ? str.tonumber(hs) : 1.0
        m := hn * 60.0
    m

getHourRange(hour) =>
    int start = hour
    int end = hour + 1
    if end == 24
        end := 0
    str.tostring(start) + "-" + str.tostring(end)

processTradesForPeriod(periodMillis, currentTime) =>
    array<int> hourCounts = array.new<int>(24, 0)
    array<int> hourWins = array.new<int>(24, 0)
    array<int> hourLosses = array.new<int>(24, 0)
    int totalSignals = 0
    int totalWins = 0
    int totalLosses = 0
    int closedTradesCount = array.size(tradeResults)
    int entryTimesCount = array.size(tradeEntryTimes)
    if closedTradesCount > 0 and entryTimesCount > 0
        int limit = math.min(closedTradesCount, entryTimesCount)
        for i = 0 to limit - 1
            int res = array.get(tradeResults, i)
            if res == 1 or res == -1
                int entryTime = array.get(tradeEntryTimes, i)
                if entryTime >= currentTime - periodMillis and entryTime <= currentTime
                    totalSignals += 1
                    int hr = hour(entryTime)
                    array.set(hourCounts, hr, array.get(hourCounts, hr) + 1)
                    if res == 1
                        totalWins += 1
                        array.set(hourWins, hr, array.get(hourWins, hr) + 1)
                    else if res == -1
                        totalLosses += 1
                        array.set(hourLosses, hr, array.get(hourLosses, hr) + 1)
    int bestHourWins = -1
    int maxWins = -1
    for hr = 0 to 23
        int w = array.get(hourWins, hr)
        if w > maxWins
            maxWins := w
            bestHourWins := hr
    int worstHourLosses = -1
    int maxLosses = -1
    for hr = 0 to 23
        int l = array.get(hourLosses, hr)
        if l > maxLosses
            maxLosses := l
            worstHourLosses := hr
    int bestHourWinRate = -1
    int bestHourWinRateCount = 0
    float bestRate = -1.0
    for hr = 0 to 23
        int total = array.get(hourCounts, hr)
        if total > 0
            float rate = array.get(hourWins, hr) / total
            if rate > bestRate
                bestRate := rate
                bestHourWinRate := hr
                bestHourWinRateCount := array.get(hourWins, hr)
    int bestHourSignals = -1
    int maxSignals = -1
    for hr = 0 to 23
        int cnt = array.get(hourCounts, hr)
        if cnt > maxSignals
            maxSignals := cnt
            bestHourSignals := hr
    string bestSigRange = (bestHourSignals == -1) ? "---" : getHourRange(bestHourSignals) + " (" + str.tostring(maxSignals) + ")"
    string bestWinRange = (bestHourWins == -1) ? "---" : getHourRange(bestHourWins) + " (" + str.tostring(maxWins) + ")"
    string bestRateRange = (bestHourWinRate == -1) ? "---" : getHourRange(bestHourWinRate) + " (" + str.tostring(bestHourWinRateCount) + "/" + str.tostring(array.get(hourCounts, bestHourWinRate)) + "=" + str.tostring(math.round(bestRate*100)) + "%)"
    string worstLossRange = (worstHourLosses == -1) ? "---" : getHourRange(worstHourLosses) + " (" + str.tostring(maxLosses) + ")"
    [totalSignals, totalWins, totalLosses, bestSigRange, bestWinRange, bestRateRange, worstLossRange]

// ==================== شناسایی کندل مادر (قانون اصلی) ====================
bool isMother = false
if bar_index >= 2
    float currRange = high[1] - low[1]
    float prevRange = high[2] - low[2]
    bool bigger = currRange > prevRange
    bool candleGreen = close[1] > open[1]
    bool candleRed   = close[1] < open[1]
    bool oppositeColor = (candleGreen and close[2] < open[2]) or (candleRed and close[2] > open[2])
    isMother := bigger and oppositeColor

    if isMother
        float motherHigh = high[1]
        float motherLow  = low[1]
        int dir = candleGreen ? 1 : -1
        float motherRange = motherHigh - motherLow

        float entry = na
        float sl = na
        float tp = na
        if dir == 1
            entry := motherLow + motherRange * entryPercent
            sl := motherLow - motherRange * slAdjustPercent / 100
            float riskDist = entry - sl
            tp := entry + riskDist * riskRewardRatio + motherRange * tpAdjustPercent / 100
            if tp <= entry
                tp := entry + syminfo.mintick * 10
        else
            entry := motherHigh - motherRange * entryPercent
            sl := motherHigh + motherRange * slAdjustPercent / 100
            float riskDist = sl - entry
            tp := entry - riskDist * riskRewardRatio - motherRange * tpAdjustPercent / 100
            if tp >= entry
                tp := entry - syminfo.mintick * 10

        float currentRiskAmount = useCompound ? (currentEquity * riskPercent / 100) : baseRiskAmount
        float requiredMargin = calcMargin(entry, sl, dir, leverage, currentRiskAmount, marketType, signalMode)
        float maxAllowed = (useCompound ? currentEquity : initialCapital) * maxMarginPercent / 100
        bool marginOk = not enableMarginFilter or (requiredMargin <= maxAllowed)

        // برچسب مادر
        float ypos = dir == 1 ? motherHigh * (1 + labelOffsetPercent) : motherLow * (1 - labelOffsetPercent)
        string motherTool = (dir==1?"🔵 لانگ":"🔴 شورت") + "\nزمان: " + str.tostring(time_close[1]) + "\nورود: " + str.tostring(entry, "#.####") + "\nحد ضرر: " + str.tostring(sl, "#.####") + "\nحد سود: " + str.tostring(tp, "#.####") + "\nنسبت R:R " + str.tostring(riskPart) + ":" + str.tostring(rewardPart) + "\nمارجین: $" + str.tostring(requiredMargin, "#.##")
        if not na(motherLabel)
            label.delete(motherLabel)
        motherLabel := label.new(bar_index-1, ypos, dir==1?"L":"S", color=dir==1?color.green:color.red, textcolor=color.white, style=dir==1?label.style_label_down:label.style_label_up, size=size.small)
        label.set_tooltip(motherLabel, motherTool)

        // ثبت در تاریخچه
        array.push(histSignalTimes, time_close[1])
        array.push(histSignalDirs, dir)
        array.push(histSignalEntries, entry)
        array.push(histSignalSLs, sl)
        array.push(histSignalTPs, tp)
        array.push(histSignalStatus, marginOk ? (inTrade ? 6 : (pendingEntry ? 7 : 0)) : 5)

        if marginOk
            if not inTrade
                if pendingEntry and replacePending
                    pendingEntry := false
                    clearPendingLines()
                if not pendingEntry
                    lastEntry := entry
                    lastSL    := sl
                    lastTP    := tp
                    lastDir   := dir
                    lastMargin := requiredMargin
                    lastPosSize := currentRiskAmount / math.abs(entry - sl)
                    signalMotherBar := bar_index - 1
                    pendingEntry := true
                    drawPendingLines(bar_index-1, entry, sl, tp, dir)
                    if array.size(histSignalStatus) > 0
                        array.set(histSignalStatus, array.size(histSignalStatus)-1, 0)
                    
                    // ارسال هشدار
                    if bar_index != lastAlertBar
                        string alertMessage = "بااسحاق میلیاردر شو\n" +
                                              "جفت ارز: " + syminfo.ticker + "\n" +
                                              "جهت: " + (dir==1?"لانگ":"شورت") + "\n" +
                                              "ورود: " + str.tostring(entry, "#.####") + "\n" +
                                              "حد سود: " + str.tostring(tp, "#.####") + "\n" +
                                              "حد ضرر: " + str.tostring(sl, "#.####") + "\n" +
                                              "مارجین: $" + str.tostring(requiredMargin, "#.##") + "\n" +
                                              "اهرم: 1:" + str.tostring(leverage, "#") + "\n" +
                                              "نسبت R:R: " + str.tostring(riskPart) + ":" + str.tostring(rewardPart) + "\n" +
                                              "زمان سیگنال: " + str.tostring(time_close[1])
                        alert(alertMessage, alert.freq_once_per_bar)
                        float yLabel = high[1] + (high[1] - low[1]) * 0.5
                        label alertLabel = label.new(bar_index-1, yLabel, "🔔 " + syminfo.ticker + " | " + (dir==1?"لانگ":"شورت") + "\nورود: " + str.tostring(entry, "#.##") + " | TP: " + str.tostring(tp, "#.##") + " | SL: " + str.tostring(sl, "#.##"), 
                             color=color.new(color.yellow, 0), textcolor=color.black, style=label.style_label_down, size=size.small)
                        label.set_tooltip(alertLabel, alertMessage)
                        array.push(signalLabels, alertLabel)
                        lastAlertBar := bar_index
            else
                // در معامله هستیم، سیگنال را صف می‌کنیم
                queuedEntry := entry
                queuedSL    := sl
                queuedTP    := tp
                queuedDir   := dir
                queuedMargin := requiredMargin
                queuedPosSize := currentRiskAmount / math.abs(entry - sl)
                queuedMotherBar := bar_index - 1
                if array.size(histSignalStatus) > 0
                    array.set(histSignalStatus, array.size(histSignalStatus)-1, 6)

// ==================== انقضای سیگنال معلق ====================
if pendingEntry and not inTrade and (bar_index - signalMotherBar) > signalExpiryBars
    pendingEntry := false
    if array.size(histSignalStatus) > 0
        array.set(histSignalStatus, array.size(histSignalStatus)-1, 2)
    array.push(expiredSignalTimes, time_close)
    array.push(expiredSignalBars, signalMotherBar)
    array.push(expiredSignalEntries, lastEntry)
    array.push(expiredSignalSLs, lastSL)
    array.push(expiredSignalTPs, lastTP)
    array.push(expiredSignalMargins, lastMargin)
    array.push(expiredSignalDir, lastDir)
    array.push(expiredHitTP, 0)
    array.push(expiredHitBar, bar_index)
    clearPendingLines()
    string expiryTool = "⏰ سیگنال منقضی شد\n" +
                       "جهت: " + (lastDir==1?"لانگ":"شورت") + "\n" +
                       "ورود: " + str.tostring(lastEntry, "#.####") + "\n" +
                       "حد ضرر: " + str.tostring(lastSL, "#.####") + "\n" +
                       "حد سود: " + str.tostring(lastTP, "#.####") + "\n" +
                       "مارجین: $" + str.tostring(lastMargin, "#.##")
    label el = label.new(signalMotherBar, high, "منقضی", color=color.red, textcolor=color.white, style=label.style_label_up, size=size.tiny)
    label.set_tooltip(el, expiryTool)
    array.push(signalLabels, el)
    lastEntry := na
    lastSL := na
    lastTP := na
    lastDir := 0
    lastMargin := 0.0
    lastPosSize := 0.0

// ==================== بررسی برخورد سیگنال‌های منقضی ====================
if array.size(expiredHitTP) > 0
    int startIdx = math.max(0, array.size(expiredHitTP) - 200)
    for i = startIdx to array.size(expiredHitTP) - 1
        if array.get(expiredHitTP, i) == 0 and bar_index > array.get(expiredSignalBars, i) and bar_index - array.get(expiredSignalBars, i) <= 100
            float entryLvl = array.get(expiredSignalEntries, i)
            float slLvl = array.get(expiredSignalSLs, i)
            float tpLvl = array.get(expiredSignalTPs, i)
            int dir = array.get(expiredSignalDir, i)
            bool hitTP = (dir == 1 and high >= tpLvl) or (dir == -1 and low <= tpLvl)
            bool hitSL = (dir == 1 and low <= slLvl) or (dir == -1 and high >= slLvl)
            if hitTP or hitSL
                array.set(expiredHitTP, i, hitTP ? 1 : -1)
                array.set(expiredHitBar, i, bar_index)

// ==================== ورود به معامله (اصلاح‌شده) ====================
if pendingEntry and not inTrade and not na(lastEntry)
    // شرط ورود: برخورد با entry و تأیید عبور
    bool hitEntry = false
    if lastDir == 1
        hitEntry := (low <= lastEntry) and (close > lastEntry or high > lastEntry)
    else if lastDir == -1
        hitEntry := (high >= lastEntry) and (close < lastEntry or low < lastEntry)

    if hitEntry
        // بررسی برخورد همزمان TP و SL در همین کندل
        bool hitTPThisBar = (lastDir == 1 and high >= lastTP) or (lastDir == -1 and low <= lastTP)
        bool hitSLThisBar = (lastDir == 1 and low <= lastSL) or (lastDir == -1 and high >= lastSL)
        bool allowEntry = true

        if hitTPThisBar or hitSLThisBar
            bool candleUp = close > open
            bool candleDown = close < open
            if lastDir == 1
                if hitTPThisBar and candleDown
                    allowEntry := false
                if hitSLThisBar and candleUp
                    allowEntry := false
            else // شورت
                if hitTPThisBar and candleUp
                    allowEntry := false
                if hitSLThisBar and candleDown
                    allowEntry := false

        if allowEntry
            int motherBar = signalMotherBar
            float entryPrice = lastEntry
            float slPrice = lastSL
            float tpPrice = lastTP
            int dirTrade = lastDir
            float marginUsed = lastMargin
            int entryOffset = bar_index - motherBar

            inTrade := true
            tradeEntry := entryPrice
            tradeSL := slPrice
            tradeTP := tpPrice
            tradeDir := dirTrade
            tradeStartBar := bar_index
            tradeMotherBar := motherBar
            tradeMarginValue := marginUsed
            pendingEntry := false

            array.push(tradeMotherBars, motherBar)
            array.push(tradeEntriesArr, entryPrice)
            array.push(tradeSLsArr, slPrice)
            array.push(tradeTPsArr, tpPrice)
            array.push(tradeDirsArr, dirTrade)
            array.push(tradeExitBarsArr, na)
            array.push(tradeEntryOffsets, entryOffset)
            array.push(tradeMarginsArr, marginUsed)
            array.push(tradePnLArr, 0.0)
            array.push(tradeEntryTimes, time_close)

            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 1)

            clearPendingLines()
            label al = label.new(bar_index, high, "فعال", color=color.new(color.orange, 80), textcolor=color.white, style=label.style_label_up, size=size.tiny)
            label.set_tooltip(al, "✅ معامله فعال شد در " + str.tostring(time_close) + "\nورود: " + str.tostring(tradeEntry, "#.####") + "\nحد ضرر: " + str.tostring(tradeSL, "#.####") + "\nحد سود: " + str.tostring(tradeTP, "#.####") + "\nمارجین: $" + str.tostring(marginUsed, "#.##") + "\nتأخیر ورود: " + str.tostring(entryOffset) + " کندل")
            array.push(signalLabels, al)
            updateOpenTradeLines()
        else
            // ورود ممنوع
            pendingEntry := false
            clearPendingLines()
            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 5)
            lastEntry := na
            lastSL := na
            lastTP := na
            lastDir := 0
            lastMargin := 0.0
            lastPosSize := 0.0

// ==================== مدیریت معامله (خروج) ====================
if inTrade
    bool hitTPThisBar = (tradeDir == 1 and high >= tradeTP) or (tradeDir == -1 and low <= tradeTP)
    bool hitSLThisBar = (tradeDir == 1 and low <= tradeSL) or (tradeDir == -1 and high >= tradeSL)
    bool expired = (bar_index - tradeStartBar) >= tradeExpiryBars
    bool shouldExit = false
    bool isWin = false

    if hitTPThisBar or hitSLThisBar
        if hitTPThisBar and hitSLThisBar
            bool candleUp = close > open
            bool candleDown = close < open
            if tradeDir == 1
                if candleUp
                    shouldExit := true
                    isWin := false   // ابتدا SL سپس TP
                else if candleDown
                    shouldExit := true
                    isWin := true    // ابتدا TP سپس SL
                else
                    shouldExit := true
                    isWin := true
            else
                if candleUp
                    shouldExit := true
                    isWin := true    // ابتدا TP سپس SL (برای شورت TP پایین‌تر است)
                else if candleDown
                    shouldExit := true
                    isWin := false   // ابتدا SL سپس TP
                else
                    shouldExit := true
                    isWin := true
        else
            shouldExit := true
            isWin := hitTPThisBar
    else if expired
        shouldExit := true
        isWin := false

    if shouldExit
        float exitPrice = na
        int res = 0
        float pnl = 0.0
        float currentRiskUsed = useCompound ? (currentEquity * riskPercent / 100) : baseRiskAmount

        if expired
            exitPrice := close
            res := 0
            pnl := 0.0
            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 2)
        else if isWin
            exitPrice := tradeTP
            res := 1
            pnl := useCompound ? (riskRewardRatio * currentRiskUsed) : (baseRiskAmount * riskRewardRatio)
            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 3)
        else
            exitPrice := tradeSL
            res := -1
            pnl := useCompound ? (-currentRiskUsed) : (-baseRiskAmount)
            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 4)

        currentEquity := currentEquity + pnl

        array.push(tradeExitPrices, exitPrice)
        array.push(tradeResults, res)
        array.push(tradeEndBarIndexes, bar_index)
        array.push(tradePnLDollar, pnl)
        array.push(tradeMargins, lastMargin)
        array.push(tradePositionSizes, lastPosSize)
        array.push(tradeEndTimes, time_close)

        int lastIdx = array.size(tradeExitBarsArr) - 1
        if lastIdx >= 0
            array.set(tradeExitBarsArr, lastIdx, bar_index)
            array.set(tradePnLArr, lastIdx, pnl)
            int mother = array.get(tradeMotherBars, lastIdx)
            float entryHist = array.get(tradeEntriesArr, lastIdx)
            float slHist = array.get(tradeSLsArr, lastIdx)
            float tpHist = array.get(tradeTPsArr, lastIdx)
            int dirHist = array.get(tradeDirsArr, lastIdx)
            drawHistoricalTradeLines(mother, bar_index, entryHist, slHist, tpHist, dirHist)

            int entryOffsetTrade = array.get(tradeEntryOffsets, lastIdx)
            int exitOffsetTrade = bar_index - mother
            float marginTrade = array.get(tradeMarginsArr, lastIdx)
            float pnlTrade = pnl
            string dirStr = dirHist == 1 ? "لانگ" : "شورت"
            string resultEmoji = (res==1) ? "✅" : (res==-1 ? "❌" : "⌛")
            string resultName = (res==1) ? "سود" : (res==-1 ? "ضرر" : "انقضا")
            string detailedTool = resultEmoji + " " + resultName + " (" + dirStr + ")\n" +
                                 "ورود: " + str.tostring(entryHist, "#.####") + " (بعد از " + str.tostring(entryOffsetTrade) + " کندل)\n" +
                                 "خروج: " + str.tostring(exitPrice, "#.####") + " (بعد از " + str.tostring(exitOffsetTrade) + " کندل)\n" +
                                 "حد ضرر: " + str.tostring(slHist, "#.####") + "\n" +
                                 "حد سود: " + str.tostring(tpHist, "#.####") + "\n" +
                                 "مارجین مورد نیاز: $" + str.tostring(marginTrade, "#.##") + "\n" +
                                 "سود/زیان: $" + str.tostring(pnlTrade, "#.##")
            string emojiLabel = (res==1) ? "✅" : (res==-1 ? "❌" : "⌛")
            color bg = (res==1) ? color.new(color.green, 70) : (res==-1 ? color.new(color.red, 70) : color.new(color.gray, 70))
            float y = (dirHist == 1) ? high[1] + syminfo.mintick*10 : low[1] - syminfo.mintick*10
            label hl = label.new(mother, y, emojiLabel + " " + (dirHist==1?"L":"S"), color=bg, textcolor=color.white, style=label.style_label_up, size=size.tiny)
            label.set_tooltip(hl, detailedTool)
            array.push(historyLabels, hl)

        // خروج از معامله
        inTrade := false
        tradeEntry := na
        tradeSL := na
        tradeTP := na
        tradeDir := 0
        tradeStartBar := -1
        tradeMotherBar := -1
        tradeMarginValue := 0.0
        for line in openTradeLines
            line.delete(line)
        array.clear(openTradeLines)

        // بررسی سیگنال صف‌شده
        if not na(queuedEntry)
            lastEntry := queuedEntry
            lastSL    := queuedSL
            lastTP    := queuedTP
            lastDir   := queuedDir
            lastMargin := queuedMargin
            lastPosSize := queuedPosSize
            signalMotherBar := queuedMotherBar
            pendingEntry := true
            drawPendingLines(signalMotherBar, lastEntry, lastSL, lastTP, lastDir)
            queuedEntry := na
            queuedSL := na
            queuedTP := na
            queuedDir := 0
            queuedMargin := 0.0
            queuedPosSize := 0.0
            queuedMotherBar := -1
            if array.size(histSignalStatus) > 0
                array.set(histSignalStatus, array.size(histSignalStatus)-1, 0)
        else
            clearPendingLines()
            lastEntry := na
            lastSL := na
            lastTP := na
            lastDir := 0
            lastMargin := 0.0
            lastPosSize := 0.0
    else
        // به‌روزرسانی سود شناور
        float curr = close
        tradePnL := (tradeDir == 1) ? (curr - tradeEntry) / tradeEntry * 100 : (tradeEntry - curr) / tradeEntry * 100
        if bar_index % 5 == 0
            label fl = label.new(bar_index, high, "⚡", color=color.new(color.yellow, 80), textcolor=color.white, style=label.style_label_up, size=size.tiny)
            label.set_tooltip(fl, "فعال: " + (tradeDir==1?"لانگ":"شورت") + "\nسود/زیان شناور: " + str.tostring(tradePnL, "#.##") + "%")
            array.push(signalLabels, fl)
        updateOpenTradeLines()

// ==================== جداول نمایشی ====================
if showSignalTable
    color bgDark = color.new(color.black, 0)
    color bgHeader = color.new(color.gray, 40)
    color brightRed = color.new(color.red, 0)
    color brightGreen = color.new(color.lime, 0)
    color textWhite = color.white

    var table signalTable = table.new(position.top_right, 2, 10, bgcolor=bgDark, border_width=1, border_color=color.gray)
    table.cell(signalTable, 0, 0, "📡 سیگنال", text_color=color.yellow, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
    table.merge_cells(signalTable, 0, 0, 1, 0)
    
    if not na(tradeEntry)
        table.cell(signalTable, 0, 1, "جهت:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 1, tradeDir==1?"لانگ":"شورت", text_color=tradeDir==1?brightGreen:brightRed, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 2, "ورود:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 2, str.tostring(tradeEntry, "#.##"), text_color=color.aqua, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 3, "مارجین:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 3, "$" + str.tostring(tradeMarginValue, "#.##"), text_color=color.orange, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 4, "TP:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 4, str.tostring(tradeTP, "#.##"), text_color=brightGreen, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 5, "SL:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 5, str.tostring(tradeSL, "#.##"), text_color=brightRed, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 6, "R:R / سود:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        string rrText = str.tostring(riskPart) + ":" + str.tostring(rewardPart)
        float currentRiskDisplay = useCompound ? (currentEquity * riskPercent / 100) : baseRiskAmount
        float pnlDollar = (tradeDir == 1 ? (close - tradeEntry) : (tradeEntry - close)) / tradeEntry * currentRiskDisplay * leverage
        string pnlDisplay = " (شناور: $" + str.tostring(pnlDollar, "#.##") + ")"
        table.cell(signalTable, 1, 6, rrText + pnlDisplay, text_color=color.yellow, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 7, "اهرم:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 7, "1:" + str.tostring(leverage, "#"), text_color=color.aqua, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 8, "وضعیت سیگنال:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 8, "فعال", text_color=brightGreen, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 9, "وضعیت معامله:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 9, "در حال اجرا", text_color=brightGreen, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
    else if pendingEntry
        table.cell(signalTable, 0, 1, "جهت:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 1, lastDir==1?"لانگ":"شورت", text_color=lastDir==1?brightGreen:brightRed, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 2, "ورود:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 2, str.tostring(lastEntry, "#.##"), text_color=color.aqua, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 3, "مارجین:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 3, "$" + str.tostring(lastMargin, "#.##"), text_color=color.orange, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 4, "TP:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 4, str.tostring(lastTP, "#.##"), text_color=brightGreen, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 5, "SL:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 5, str.tostring(lastSL, "#.##"), text_color=brightRed, text_size=size.large, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 6, "R:R:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 6, str.tostring(riskPart) + ":" + str.tostring(rewardPart), text_color=color.yellow, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 7, "اهرم:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 7, "1:" + str.tostring(leverage, "#"), text_color=color.aqua, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 8, "وضعیت سیگنال:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 8, "منتظر برخورد", text_color=color.orange, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        table.cell(signalTable, 0, 9, "وضعیت معامله:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 9, "بدون معامله", text_color=color.gray, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
    else
        table.cell(signalTable, 0, 1, "وضعیت:", text_color=textWhite, text_size=size.small, bgcolor=color.gray, text_halign=text.align_right)
        table.cell(signalTable, 1, 1, "در انتظار سیگنال", text_color=color.orange, text_size=size.small, bgcolor=bgDark, text_halign=text.align_left)
        for row = 2 to 9
            table.cell(signalTable, 0, row, "", text_color=color.gray, text_size=size.small, bgcolor=bgDark)
            table.cell(signalTable, 1, row, "---", text_color=color.gray, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)

// ==================== جداول دیگر در آخرین کندل ====================
if barstate.islast
    color bgDark = color.new(color.black, 0)
    color bgHeader = color.new(color.gray, 40)
    color brightRed = color.new(color.red, 0)
    color brightGreen = color.new(color.lime, 0)
    color textWhite = color.white

    // ---- جدول تحلیل ساعتی ----
    if showHourlyAnalysis
        int now = time_close
        int dayMillis = 24*60*60*1000
        int weekMillis = 7*dayMillis
        int monthMillis = 30*dayMillis
        int quarterMillis = 3*monthMillis
        int halfYearMillis = 6*monthMillis
        int yearMillis = 365*dayMillis

        [t24h, w24h, l24h, bestSig24, bestWin24, bestRate24, worstLoss24] = processTradesForPeriod(dayMillis, now)
        [t48h, w48h, l48h, bestSig48, bestWin48, bestRate48, worstLoss48] = processTradesForPeriod(2*dayMillis, now)
        [t1w, w1w, l1w, bestSig1w, bestWin1w, bestRate1w, worstLoss1w] = processTradesForPeriod(weekMillis, now)
        [t1m, w1m, l1m, bestSig1m, bestWin1m, bestRate1m, worstLoss1m] = processTradesForPeriod(monthMillis, now)
        [t3m, w3m, l3m, bestSig3m, bestWin3m, bestRate3m, worstLoss3m] = processTradesForPeriod(quarterMillis, now)
        [t6m, w6m, l6m, bestSig6m, bestWin6m, bestRate6m, worstLoss6m] = processTradesForPeriod(halfYearMillis, now)
        [t1y, w1y, l1y, bestSig1y, bestWin1y, bestRate1y, worstLoss1y] = processTradesForPeriod(yearMillis, now)

        var table hourlyTable = table.new(position.bottom_left, 8, 9, bgcolor=bgDark, border_width=2, border_color=color.gray)
        table.cell(hourlyTable, 0, 0, "بازه", text_color=color.yellow, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 1, 0, "کل", text_color=color.yellow, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 2, 0, "سود", text_color=brightGreen, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 3, 0, "ضرر", text_color=brightRed, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 4, 0, "بیشترین سیگنال\n(تعداد)", text_color=color.yellow, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 5, 0, "بیشترین سود\n(تعداد)", text_color=brightGreen, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 6, 0, "بهترین نرخ موفقیت\n(سود/کل)", text_color=color.yellow, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(hourlyTable, 7, 0, "بیشترین ضرر\n(تعداد)", text_color=brightRed, text_size=size.small, bgcolor=bgHeader, text_halign=text.align_center)

        // ساخت آرایه‌ها با استفاده از array.new و push
        array<string> periods = array.new<string>()
        periods.push("24س")
        periods.push("48س")
        periods.push("اهفته")
        periods.push("1ماه")
        periods.push("3ماه")
        periods.push("6ماه")
        periods.push("1سال")
        
        array<int> totals = array.new<int>()
        totals.push(t24h)
        totals.push(t48h)
        totals.push(t1w)
        totals.push(t1m)
        totals.push(t3m)
        totals.push(t6m)
        totals.push(t1y)
        
        array<int> wins = array.new<int>()
        wins.push(w24h)
        wins.push(w48h)
        wins.push(w1w)
        wins.push(w1m)
        wins.push(w3m)
        wins.push(w6m)
        wins.push(w1y)
        
        array<int> losses = array.new<int>()
        losses.push(l24h)
        losses.push(l48h)
        losses.push(l1w)
        losses.push(l1m)
        losses.push(l3m)
        losses.push(l6m)
        losses.push(l1y)
        
        array<string> sigs = array.new<string>()
        sigs.push(bestSig24)
        sigs.push(bestSig48)
        sigs.push(bestSig1w)
        sigs.push(bestSig1m)
        sigs.push(bestSig3m)
        sigs.push(bestSig6m)
        sigs.push(bestSig1y)
        
        array<string> winRanges = array.new<string>()
        winRanges.push(bestWin24)
        winRanges.push(bestWin48)
        winRanges.push(bestWin1w)
        winRanges.push(bestWin1m)
        winRanges.push(bestWin3m)
        winRanges.push(bestWin6m)
        winRanges.push(bestWin1y)
        
        array<string> rates = array.new<string>()
        rates.push(bestRate24)
        rates.push(bestRate48)
        rates.push(bestRate1w)
        rates.push(bestRate1m)
        rates.push(bestRate3m)
        rates.push(bestRate6m)
        rates.push(bestRate1y)
        
        array<string> lossesR = array.new<string>()
        lossesR.push(worstLoss24)
        lossesR.push(worstLoss48)
        lossesR.push(worstLoss1w)
        lossesR.push(worstLoss1m)
        lossesR.push(worstLoss3m)
        lossesR.push(worstLoss6m)
        lossesR.push(worstLoss1y)

        for row = 1 to 7
            table.cell(hourlyTable, 0, row, array.get(periods, row-1), text_color=textWhite, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 1, row, str.tostring(array.get(totals, row-1)), text_color=textWhite, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 2, row, str.tostring(array.get(wins, row-1)), text_color=brightGreen, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 3, row, str.tostring(array.get(losses, row-1)), text_color=brightRed, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 4, row, array.get(sigs, row-1), text_color=color.aqua, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 5, row, array.get(winRanges, row-1), text_color=brightGreen, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 6, row, array.get(rates, row-1), text_color=color.yellow, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(hourlyTable, 7, row, array.get(lossesR, row-1), text_color=brightRed, text_size=size.small, bgcolor=bgDark, text_halign=text.align_center)

    // ---- جدول Period ----
    if showPeriodTable
        float minutesPerCandle = getMinutesPerCandle()
        array<string> periodNames = array.new<string>()
        array<float> periodMinutes = array.new<float>()
        
        periodNames.push("1H")
        periodMinutes.push(60.0)
        periodNames.push("4H")
        periodMinutes.push(240.0)
        periodNames.push("12H")
        periodMinutes.push(720.0)
        periodNames.push("1D")
        periodMinutes.push(1440.0)
        periodNames.push("1W")
        periodMinutes.push(10080.0)
        periodNames.push("1M")
        periodMinutes.push(43200.0)
        periodNames.push("3M")
        periodMinutes.push(129600.0)
        periodNames.push("6M")
        periodMinutes.push(259200.0)
        periodNames.push("1Y")
        periodMinutes.push(518400.0)

        var table periodTable = table.new(position.bottom_right, 9, 15, bgcolor=bgDark, border_width=1, border_color=color.gray)
        table.cell(periodTable, 0, 0, "T", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 1, 0, "TS", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 2, 0, "سود", text_color=brightGreen, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 3, 0, "ضرر", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 4, 0, "%", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 5, 0, "$", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 6, 0, "Win%", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 7, 0, "منقضی", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(periodTable, 8, 0, "منقضی ض/س", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)

        int periodRow = 1
        for idx = 0 to array.size(periodMinutes) - 1
            float targetMin = array.get(periodMinutes, idx)
            string periodName = array.get(periodNames, idx)
            int requiredCandles = math.floor(targetMin / minutesPerCandle)
            if requiredCandles < 1
                requiredCandles := 1
            if bar_index >= requiredCandles
                int startBar = bar_index - requiredCandles
                int totalTrades = 0
                int wins = 0
                int losses = 0
                int expiredTrades = 0
                float sumPnL = 0.0
                if array.size(tradeEndBarIndexes) > 0
                    for j = 0 to array.size(tradeEndBarIndexes) - 1
                        int endBar = array.get(tradeEndBarIndexes, j)
                        if endBar >= startBar and endBar <= bar_index
                            totalTrades += 1
                            if j < array.size(tradeResults)
                                int r = array.get(tradeResults, j)
                                if r == 1
                                    wins += 1
                                else if r == -1
                                    losses += 1
                                else if r == 0
                                    expiredTrades += 1
                                if j < array.size(tradePnLDollar)
                                    sumPnL += array.get(tradePnLDollar, j)
                int sigExp = 0
                int expProfit = 0
                int expLoss = 0
                if array.size(expiredSignalTimes) > 0
                    int startTime = time_close - int(targetMin * 60000)
                    for j = 0 to array.size(expiredSignalTimes) - 1
                        int expTime = array.get(expiredSignalTimes, j)
                        if expTime >= startTime and expTime <= time_close
                            sigExp += 1
                            if j < array.size(expiredHitTP)
                                int hit = array.get(expiredHitTP, j)
                                if hit == 1
                                    expProfit += 1
                                else if hit == -1
                                    expLoss += 1
                if totalTrades > 0 or sigExp > 0
                    float currentEquityForPeriod = initialCapital + sumPnL
                    float returnPercent = (currentEquityForPeriod - initialCapital) / initialCapital * 100
                    float winRate = totalTrades > 0 ? (wins / totalTrades) * 100 : 0
                    string hitDisplay = str.tostring(expProfit) + "/" + str.tostring(expLoss)
                    color hitColor = (expProfit > expLoss) ? color.green : (expLoss > expProfit) ? color.red : color.yellow
                    table.cell(periodTable, 0, periodRow, periodName, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 1, periodRow, str.tostring(totalTrades), text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 2, periodRow, str.tostring(wins), text_color=brightGreen, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 3, periodRow, str.tostring(losses), text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 4, periodRow, str.tostring(returnPercent, "#.##") + "%", text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 5, periodRow, "$" + str.tostring(currentEquityForPeriod, "#.##"), text_color=color.aqua, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 6, periodRow, str.tostring(winRate, "#.##") + "%", text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 7, periodRow, str.tostring(sigExp), text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    table.cell(periodTable, 8, periodRow, hitDisplay, text_color=hitColor, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                    periodRow += 1
        if periodRow == 1
            table.cell(periodTable, 0, 1, "No data", text_color=color.gray, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.merge_cells(periodTable, 0, 1, 8, 1)

    // ---- جدول Compound ----
    if showCompoundTable
        float minutesPerCandle = getMinutesPerCandle()
        array<string> periodNames = array.new<string>()
        array<float> periodMinutes = array.new<float>()
        
        periodNames.push("1H")
        periodMinutes.push(60.0)
        periodNames.push("4H")
        periodMinutes.push(240.0)
        periodNames.push("12H")
        periodMinutes.push(720.0)
        periodNames.push("1D")
        periodMinutes.push(1440.0)
        periodNames.push("1W")
        periodMinutes.push(10080.0)
        periodNames.push("1M")
        periodMinutes.push(43200.0)
        periodNames.push("3M")
        periodMinutes.push(129600.0)
        periodNames.push("6M")
        periodMinutes.push(259200.0)
        periodNames.push("1Y")
        periodMinutes.push(518400.0)

        var table compoundTable = table.new(position.top_left, 5, 12, bgcolor=bgDark, border_width=1, border_color=color.gray)
        table.cell(compoundTable, 0, 0, "📈 سود مرکب", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.merge_cells(compoundTable, 0, 0, 4, 0)
        table.cell(compoundTable, 0, 1, "بازه", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(compoundTable, 1, 1, "سود/ضرر", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(compoundTable, 2, 1, "دارایی ساده", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(compoundTable, 3, 1, "بازده مرکب%", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(compoundTable, 4, 1, "دارایی نهایی مرکب", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)

        int compoundRow = 2
        for idx = 0 to array.size(periodMinutes) - 1
            float targetMin = array.get(periodMinutes, idx)
            string periodName = array.get(periodNames, idx)
            int requiredCandles = math.floor(targetMin / minutesPerCandle)
            if requiredCandles < 1
                requiredCandles := 1
            if bar_index >= requiredCandles
                int startBar = bar_index - requiredCandles
                array<int> tradesInPeriod = array.new<int>()
                for j = 0 to array.size(tradeEndBarIndexes) - 1
                    int endBar = array.get(tradeEndBarIndexes, j)
                    if endBar >= startBar and endBar <= bar_index
                        array.push(tradesInPeriod, j)
                if array.size(tradesInPeriod) == 0
                    continue
                int winCount = 0
                int lossCount = 0
                float sumPnL = 0.0
                for j = 0 to array.size(tradesInPeriod) - 1
                    int idxTrade = array.get(tradesInPeriod, j)
                    if idxTrade < array.size(tradeResults)
                        int res = array.get(tradeResults, idxTrade)
                        if res == 1
                            winCount += 1
                        else if res == -1
                            lossCount += 1
                    if idxTrade < array.size(tradePnLDollar)
                        sumPnL += array.get(tradePnLDollar, idxTrade)
                float simpleEquity = initialCapital + sumPnL
                float compoundEquity = initialCapital
                for j = 0 to array.size(tradesInPeriod) - 1
                    int idxTrade = array.get(tradesInPeriod, j)
                    if idxTrade < array.size(tradeResults)
                        int res = array.get(tradeResults, idxTrade)
                        if res == 1
                            compoundEquity := compoundEquity * (1 + (riskRewardRatio * riskPercent) / 100)
                        else if res == -1
                            compoundEquity := compoundEquity * (1 - riskPercent / 100)
                float compoundPercent = (compoundEquity - initialCapital) / initialCapital * 100
                string winLossText = str.tostring(winCount) + "/" + str.tostring(lossCount)
                color profitColor = compoundEquity >= initialCapital ? brightGreen : brightRed
                table.cell(compoundTable, 0, compoundRow, periodName, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                table.cell(compoundTable, 1, compoundRow, winLossText, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                table.cell(compoundTable, 2, compoundRow, "$" + str.tostring(simpleEquity, "#.##"), text_color=color.aqua, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                table.cell(compoundTable, 3, compoundRow, str.tostring(compoundPercent, "#.##") + "%", text_color=profitColor, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                table.cell(compoundTable, 4, compoundRow, "$" + str.tostring(compoundEquity, "#.##"), text_color=profitColor, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
                compoundRow += 1
                if compoundRow > 11
                    break

    // ---- جدول History ----
    if showHistoryTable and array.size(histSignalTimes) > 0
        var table historyTable = table.new(position.bottom_left, 6, 10, bgcolor=bgDark, border_width=1, border_color=color.gray)
        table.cell(historyTable, 0, 0, "🕒 تاریخچه", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.merge_cells(historyTable, 0, 0, 5, 0)
        table.cell(historyTable, 0, 1, "زمان", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(historyTable, 1, 1, "جهت", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(historyTable, 2, 1, "ورود", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(historyTable, 3, 1, "TP", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(historyTable, 4, 1, "SL", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(historyTable, 5, 1, "وضعیت", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)

        int startIdx = array.size(histSignalTimes) > 7 ? array.size(histSignalTimes) - 7 : 0
        int rowHist = 2
        for idx = startIdx to array.size(histSignalTimes) - 1
            int t = array.get(histSignalTimes, idx)
            string timeStr = str.tostring(year(t)) + "/" + str.tostring(month(t)) + "/" + str.tostring(dayofmonth(t)) + " " + str.tostring(hour(t)) + ":" + str.tostring(minute(t))
            int dir = array.get(histSignalDirs, idx)
            float entry = array.get(histSignalEntries, idx)
            float sl = array.get(histSignalSLs, idx)
            float tp = array.get(histSignalTPs, idx)
            int status = array.get(histSignalStatus, idx)
            string statusText = ""
            color statusColor = textWhite
            if status == 0
                statusText := "منتظر"
                statusColor := color.orange
            else if status == 1
                statusText := "فعال"
                statusColor := brightGreen
            else if status == 2
                statusText := "منقضی"
                statusColor := brightRed
            else if status == 3
                statusText := "سود"
                statusColor := brightGreen
            else if status == 4
                statusText := "ضرر"
                statusColor := brightRed
            else if status == 5
                statusText := "رد"
                statusColor := color.maroon
            else if status == 6
                statusText := "ضبط"
                statusColor := color.purple
            else if status == 7
                statusText := "جایگزین"
                statusColor := color.orange
            else
                statusText := "نامشخص"
                statusColor := color.gray
            table.cell(historyTable, 0, rowHist, timeStr, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(historyTable, 1, rowHist, dir==1?"ل":"ش", text_color=dir==1?brightGreen:brightRed, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(historyTable, 2, rowHist, str.tostring(entry, "#.##"), text_color=color.aqua, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(historyTable, 3, rowHist, str.tostring(tp, "#.##"), text_color=brightGreen, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(historyTable, 4, rowHist, str.tostring(sl, "#.##"), text_color=brightRed, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(historyTable, 5, rowHist, statusText, text_color=statusColor, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            rowHist += 1
            if rowHist >= 10
                break

    // ---- جدول Custom ----
    if showCustomTable
        array<int> hourCounts = array.new<int>(24, 0)
        array<int> hourWins = array.new<int>(24, 0)
        array<int> hourLosses = array.new<int>(24, 0)
        int closedTrades = array.size(tradeResults)
        int entryCount = array.size(tradeEntryTimes)
        int limitCustom = math.min(closedTrades, entryCount)
        if limitCustom > 0
            for i = 0 to limitCustom - 1
                if i < array.size(tradeEntryTimes) and i < array.size(tradeResults)
                    int entryTime = array.get(tradeEntryTimes, i)
                    if entryTime >= startDateTime and entryTime <= endDateTime
                        int res = array.get(tradeResults, i)
                        if res == 1 or res == -1
                            int h = hour(entryTime)
                            array.set(hourCounts, h, array.get(hourCounts, h) + 1)
                            if res == 1
                                array.set(hourWins, h, array.get(hourWins, h) + 1)
                            else
                                array.set(hourLosses, h, array.get(hourLosses, h) + 1)
        var table customTable = table.new(position.bottom_center, 12, 15, bgcolor=bgDark, border_width=1, border_color=color.gray)
        table.cell(customTable, 0, 0, "📋 تحلیل سفارشی ساعات", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.merge_cells(customTable, 0, 0, 11, 0)
        string dateRange = "از " + str.tostring(year(startDateTime)) + "/" + str.tostring(month(startDateTime)) + "/" + str.tostring(dayofmonth(startDateTime)) + 
                          " تا " + str.tostring(year(endDateTime)) + "/" + str.tostring(month(endDateTime)) + "/" + str.tostring(dayofmonth(endDateTime))
        table.cell(customTable, 0, 1, dateRange, text_color=color.aqua, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
        table.merge_cells(customTable, 0, 1, 11, 1)
        table.cell(customTable, 0, 2, "ساعت صبح", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 1, 2, "کل", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 2, 2, "سود", text_color=brightGreen, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 3, 2, "ضرر", text_color=brightRed, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 4, 2, "وین‌ریت", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 5, 2, "نتیجه", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 6, 2, "ساعت شب", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 7, 2, "کل", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 8, 2, "سود", text_color=brightGreen, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 9, 2, "ضرر", text_color=brightRed, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 10, 2, "وین‌ریت", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)
        table.cell(customTable, 11, 2, "نتیجه", text_color=color.yellow, text_size=size.tiny, bgcolor=bgHeader, text_halign=text.align_center)

        int row = 3
        for h = 0 to 11
            int totalMorning = array.get(hourCounts, h)
            int winsMorning = array.get(hourWins, h)
            int lossesMorning = array.get(hourLosses, h)
            float winRateMorning = totalMorning > 0 ? (winsMorning / totalMorning) * 100 : 0
            string resultMorning = (winsMorning > lossesMorning) ? "✅" : (lossesMorning > winsMorning) ? "❌" : "➖"
            int hEvening = h + 12
            int totalEvening = array.get(hourCounts, hEvening)
            int winsEvening = array.get(hourWins, hEvening)
            int lossesEvening = array.get(hourLosses, hEvening)
            float winRateEvening = totalEvening > 0 ? (winsEvening / totalEvening) * 100 : 0
            string resultEvening = (winsEvening > lossesEvening) ? "✅" : (lossesEvening > winsEvening) ? "❌" : "➖"
            string rangeMorning = str.tostring(h, "00") + ":00 - " + str.tostring(h, "00") + ":59"
            string rangeEvening = str.tostring(hEvening, "00") + ":00 - " + str.tostring(hEvening, "00") + ":59"
            table.cell(customTable, 0, row, rangeMorning, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 1, row, str.tostring(totalMorning), text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 2, row, str.tostring(winsMorning), text_color=brightGreen, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 3, row, str.tostring(lossesMorning), text_color=brightRed, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 4, row, str.tostring(winRateMorning, "#.##") + "%", text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 5, row, resultMorning, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 6, row, rangeEvening, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 7, row, str.tostring(totalEvening), text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 8, row, str.tostring(winsEvening), text_color=brightGreen, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 9, row, str.tostring(lossesEvening), text_color=brightRed, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 10, row, str.tostring(winRateEvening, "#.##") + "%", text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            table.cell(customTable, 11, row, resultEvening, text_color=textWhite, text_size=size.tiny, bgcolor=bgDark, text_halign=text.align_center)
            row += 1
