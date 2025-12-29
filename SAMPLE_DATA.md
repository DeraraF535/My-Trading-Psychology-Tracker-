# Sample Data Examples

This document shows example entries to help you understand the data structure.

## Example 1: Pre-Trade Entry

```json
{
  "entry_type": "pre_trade",
  "trade_date": 1703520000000,
  "symbol": "AAPL",
  "emotions": ["confident", "focused", "calm"],
  "emotion_intensity": 6,
  "confidence_level": 7,
  "stress_level": 3,
  "sleep_quality": 8,
  "thoughts": "Setup looks good with strong support at $175. RSI showing oversold conditions. Risk/reward ratio is favorable at 1:3. Feeling prepared and focused.",
  "trade_outcome": "",
  "pnl_amount": 0,
  "followed_plan": true,
  "lessons_learned": ""
}
```

**Scenario**: Morning trade setup on AAPL. Trader is well-rested, following their plan, and feels prepared but not overconfident.

---

## Example 2: Post-Trade Entry (Winning Trade)

```json
{
  "entry_type": "post_trade",
  "trade_date": 1703534400000,
  "symbol": "AAPL",
  "emotions": ["excited", "confident", "greedy"],
  "emotion_intensity": 8,
  "confidence_level": 9,
  "stress_level": 2,
  "sleep_quality": 8,
  "thoughts": "Trade went exactly as planned! Hit my first profit target within 2 hours. Feeling really good about my analysis. Tempted to increase position size on next similar setup.",
  "trade_outcome": "profit",
  "pnl_amount": 450.00,
  "followed_plan": true,
  "lessons_learned": "The setup worked perfectly. I followed my rules and took profit at my predetermined target. Need to be careful not to get overconfident - one winning trade doesn't validate the system yet. Will stick to normal position sizing."
}
```

**Scenario**: Successful trade that went according to plan. Trader is happy but recognizes the risk of overconfidence.

---

## Example 3: Post-Trade Entry (Losing Trade)

```json
{
  "entry_type": "post_trade",
  "trade_date": 1703606400000,
  "symbol": "TSLA",
  "emotions": ["frustrated", "anxious", "fearful"],
  "emotion_intensity": 9,
  "confidence_level": 3,
  "stress_level": 8,
  "sleep_quality": 5,
  "thoughts": "Got stopped out. The setup looked similar to yesterday's winner on AAPL but market conditions were different. I entered too aggressively and my stop was too tight. Feeling frustrated and questioning my strategy.",
  "trade_outcome": "loss",
  "pnl_amount": -280.00,
  "followed_plan": false,
  "lessons_learned": "I let yesterday's win influence my decision. I didn't wait for proper confirmation and entered prematurely. Also, I was comparing this setup to a different stock in different market conditions. Need to treat each trade independently and wait for my full checklist to confirm before entering."
}
```

**Scenario**: Losing trade after a win. Trader broke their rules and is now dealing with frustration and self-doubt.

---

## Example 4: Post-Trade Entry (Revenge Trading - Poor Psychology)

```json
{
  "entry_type": "post_trade",
  "trade_date": 1703610000000,
  "symbol": "SPY",
  "emotions": ["frustrated", "greedy", "anxious"],
  "emotion_intensity": 10,
  "confidence_level": 6,
  "stress_level": 10,
  "sleep_quality": 5,
  "thoughts": "Tried to make back the loss from TSLA immediately. Entered SPY without proper analysis. Just wanted to 'get even' for the day. This was purely emotional.",
  "trade_outcome": "loss",
  "pnl_amount": -180.00,
  "followed_plan": false,
  "lessons_learned": "This was revenge trading, pure and simple. I broke every rule I have. The emotions were running high, and I should have stepped away from the screen. This is exactly what I've been trying to avoid. Tomorrow, implementing a mandatory 30-minute break after any loss before considering another trade."
}
```

**Scenario**: Classic revenge trading after a loss. High emotion intensity, poor decision-making.

---

## Example 5: Pre-Trade Entry (Optimal Psychology)

```json
{
  "entry_type": "pre_trade",
  "trade_date": 1703692800000,
  "symbol": "EURUSD",
  "emotions": ["calm", "focused", "confident"],
  "emotion_intensity": 5,
  "confidence_level": 8,
  "stress_level": 2,
  "sleep_quality": 9,
  "thoughts": "After reviewing yesterday's mistakes, I took the morning off to reset. Now looking at a clean setup on EURUSD. All my checklist items are confirmed. I've sized my position appropriately for my account risk tolerance. Feeling calm and ready to execute.",
  "trade_outcome": "",
  "pnl_amount": 0,
  "followed_plan": true,
  "lessons_learned": ""
}
```

**Scenario**: Trader has recovered from previous mistakes, taken time to reset, and is now in optimal psychological state.

---

## Example 6: Post-Trade Entry (Learning from Mistakes)

```json
{
  "entry_type": "post_trade",
  "trade_date": 1703707200000,
  "symbol": "EURUSD",
  "emotions": ["calm", "focused", "confident"],
  "emotion_intensity": 4,
  "confidence_level": 8,
  "stress_level": 2,
  "sleep_quality": 9,
  "thoughts": "Trade went well. Hit profit target in 4 hours. More importantly, I followed my process perfectly and remained calm throughout. This is how trading should feel - boring and systematic, not emotional.",
  "trade_outcome": "profit",
  "pnl_amount": 320.00,
  "followed_plan": true,
  "lessons_learned": "The difference between this trade and my TSLA loss is night and day. Taking time to reset mentally was crucial. Low emotional intensity + systematic process = consistent results. This is the mental state I want to replicate."
}
```

**Scenario**: Successful trade with excellent psychology. Trader recognizes the importance of process over outcomes.

---

## Key Insights from These Examples

### 🎯 Pattern Recognition

1. **Sleep Quality Matters**: Notice how better trades correlate with higher sleep quality
2. **Emotion Intensity**: Lower intensity (4-6) tends to produce better decisions
3. **Plan Adherence**: Following the plan consistently leads to better outcomes
4. **Emotional Recovery**: Taking breaks after losses is crucial for psychological reset

### 📊 What Good AI Insights Might Detect

- **Overconfidence after wins**: Example 2 shows elevated confidence and greed
- **Revenge trading pattern**: Examples 3→4 show the dangerous cascade
- **Sleep impact**: Compare performance with sleep quality 5 vs 9
- **Optimal state**: Examples 5-6 show the psychological "sweet spot"

### 💡 Actionable Takeaways

1. **Track consistently** to build a complete picture
2. **Be brutally honest** - the app only helps if data is accurate
3. **Look for your patterns** - your psychology is unique
4. **Implement breaks** - especially after losses or wins
5. **Celebrate good process** - not just good outcomes

---

Use these examples as a reference when logging your own trades. Your entries don't need to be this detailed, but honesty and consistency are key!
