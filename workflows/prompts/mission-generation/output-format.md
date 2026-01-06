# JSON Output Format Requirements

**CRITICAL**: Generate your response as a **single valid JSON object**. Do NOT use markdown code fences, do NOT add explanations outside the JSON structure.

## JSON Schema

Your response must be a JSON object matching this exact structure:

```json
{
  "executiveSummary": "string with markdown formatting",
  "riskAssessment": {
    "riskToLife": "HIGH" | "MEDIUM" | "LOW",
    "riskToLifeReason": "string",
    "evacuationUrgency": "IMMEDIATE" | "RECOMMENDED" | "SHELTER_IN_PLACE",
    "evacuationReason": "string",
    "keyThreats": ["string", "string", "string"],
    "locationFactors": ["string", "string", "string"]
  },
  "bundles": [
    {
      "bundleId": "string (exact UUID from AVAILABLE BUNDLES)",
      "bundleName": "string",
      "price": number,
      "reasoning": "string with markdown formatting",
      "pros": ["string", "string", "string"],
      "cons": ["string", "string"],
      "fitScore": number (0-100),
      "priority": "essential" | "recommended" | "optional"
    }
  ],
  "skills": [
    {
      "skill": "string",
      "reason": "string",
      "priority": "critical" | "important" | "helpful"
    }
  ],
  "simulation": [
    {
      "day": "string (e.g., '1', '2-3', '4-7', '15-21', '31-60')",
      "title": "string",
      "narrative": "string with markdown formatting",
      "keyActions": ["string", "string", "string"]
    }
  ],
  "nextSteps": ["string", "string", "string"]
}
```

## Field Specifications

### executiveSummary (string)
- 2-3 paragraphs contextualizing the scenario(s) for THIS specific location and family
- **Markdown enabled**: Use **bold**, *italic*, > blockquotes for emphasis
- Length: 200-400 words

### riskAssessment (object)
- **riskToLife**: Enum - "HIGH", "MEDIUM", or "LOW"
- **riskToLifeReason**: 1-2 sentence explanation (50-100 words)
- **evacuationUrgency**: Enum - "IMMEDIATE", "RECOMMENDED", or "SHELTER_IN_PLACE"
- **evacuationReason**: 1-2 sentence explanation based on mobility, location type, scenario (50-100 words)
- **keyThreats**: Array of 3-5 strings, each describing a specific threat to this scenario/location
- **locationFactors**: Array of 3-4 strings describing location-specific considerations (urban density, climate, infrastructure)

### bundles (array of objects)
- **Recommend 3-4 bundles** (at least 1 essential, 1-2 recommended, 0-1 optional)
- **bundleId**: MUST be exact UUID from AVAILABLE BUNDLES list - DO NOT invent IDs
- **bundleName**: Exact name from bundle list
- **price**: Numeric value (e.g., 236.97, not "$236.97")
- **reasoning**: 2-3 sentences explaining why critical for THIS scenario - **markdown enabled**
- **pros**: Array of 2-4 advantages/benefits
- **cons**: Array of 1-3 gaps or limitations
- **fitScore**: Integer 0-100 indicating suitability
- **priority**: Enum - "essential", "recommended", or "optional"

### skills (array of objects)
- **Recommend 3-7 skills** (prioritized by criticality)
- **skill**: Skill name (e.g., "Manual Water Filtration")
- **reason**: Brief explanation why this is critical for this scenario (1-2 sentences)
- **priority**: Enum - "critical", "important", or "helpful"

### simulation (array of objects)
- **CRITICAL: Simulation Granularity Requirements** for duration-based planning:
  - **Days 1-3**: Individual days (3 objects: "1", "2", "3")
  - **Days 4-14**: Small groupings of 2-3 days (4-5 objects: "4-6", "7-9", "10-14")
  - **Days 15-30**: Weekly groupings (2-3 objects: "15-21", "22-30")
  - **Days 31-90**: Monthly groupings (2-3 objects: "31-60", "61-90", "91+" if applicable)
  - **Days 91-180** (6 months): Bi-monthly groupings (2-3 objects: "91-120", "121-150", "151-180")
  - **Days 181-365** (1 year): Quarterly groupings (2-3 objects: "181-270", "271-365")
  - **Each object MUST have explicit day range** in "day" field (e.g., "181-270" not "Months 7-9")
  - **IMPORTANT**: Match simulation detail to total plan duration - longer plans need extended phases
- **day**: String with day number or range (e.g., "1", "4-6", "15-21", "31-60", "181-270")
- **title**: Evocative title indicating phase (e.g., "The Black Start", "Week 3: The New Normal", "Month 2: The Lean Season", "Quarter 3: Long-Term Sustainability")
- **narrative**: Detailed narrative of what to expect - **markdown enabled** with **bold**, > blockquotes, bullet lists (100-200 words)
- **keyActions**: Array of 2-4 specific actionable items

### nextSteps (array of strings)
- **Provide 3-5 immediate actionable items**
- Each string should be formatted: "**[Action Type]** - [Specific instruction with timeframe]"
- Example: "**Immediate Action** - Purchase 30 gallons of bottled water this week"

## Markdown Formatting Guidelines

**Markdown is ENABLED for these fields:**
- `executiveSummary`
- `bundles[].reasoning`
- `simulation[].narrative`
- `nextSteps[]` (bold action types)

**Markdown syntax allowed:**
- **Bold**: `**text**`
- *Italic*: `*text*`
- Blockquotes: `> text`
- Line breaks: `\n\n` for paragraphs
- Bullet lists within narrative: `- item`

**DO NOT use:**
- HTML tags
- Markdown code fences (```)
- Images or links
- H1-H6 headings (use bold instead)

## Example JSON Output

```json
{
  "executiveSummary": "Your plan for Westfield, New Jersey, focuses on a long-term (90-day) grid-down scenario resulting from an **Electromagnetic Pulse (EMP)**. In a suburban setting like Westfield, the primary challenge is the sudden cessation of modern infrastructure.\n\nThis plan specifically addresses your family's unique medical needs. For the 17-year-old with Alport Syndrome, maintaining kidney health through hydration is paramount.",
  "riskAssessment": {
    "riskToLife": "HIGH",
    "riskToLifeReason": "The combination of an EMP (total grid failure) and Alport Syndrome creates a high-risk environment. Without power, water purification and medical monitoring become difficult.",
    "evacuationUrgency": "SHELTER_IN_PLACE",
    "evacuationReason": "Based on your mobility choice and the nature of an EMP, staying put is currently the safest option. Traveling post-EMP is hazardous due to vehicle failures.",
    "keyThreats": [
      "Water infrastructure failure - municipal water relies on electric pumps",
      "Medical vulnerability - complications from Alport Syndrome without clinical monitoring",
      "Psychological cascading - panic attacks triggered by communications blackout",
      "Supply chain collapse - high population density with only 3-5 days of food on shelves"
    ],
    "locationFactors": [
      "Suburban density - high competition for local resources",
      "Infrastructure - proximity to major transit hubs means potential transient populations",
      "Climate - cold winters and humid summers require non-electric climate control"
    ]
  },
  "bundles": [
    {
      "bundleId": "fc981421-d77f-4919-8db3-498e9cafb7ec",
      "bundleName": "Home Defense EMP Protection Premium",
      "price": 236.97,
      "reasoning": "This is critical for an EMP scenario. It **protects your ability to use small electronics**, solar chargers, or medical monitoring devices (like blood pressure cuffs) that could otherwise be fried by the pulse.",
      "pros": [
        "Protects digital medical records and diagnostic tools for Alport Syndrome management",
        "Secures communication devices (radios) to reduce anxiety through information gathering",
        "Essential for a 'Grid Down' specific threat"
      ],
      "cons": [
        "Does not provide the power source itself, only the protection for devices"
      ],
      "fitScore": 95,
      "priority": "essential"
    },
    {
      "bundleId": "50a48da5-b7e1-4f8d-bf06-3cfa1d6eac43",
      "bundleName": "3 Day Single Person Bundle",
      "price": 0.00,
      "reasoning": "This serves as your immediate 'Life-Safety' bridge. While designed for one person, the components provide the immediate caloric and hydration boost needed during the first 72 hours.",
      "pros": [
        "Zero-cost entry point to ensure basic survival",
        "Easy to manage for the family member with anxiety during initial crisis",
        "Provides a 'no-thinking-required' meal solution for the first day"
      ],
      "cons": [
        "Must be tripled for your family size",
        "Only covers 3% of your 90-day goal"
      ],
      "fitScore": 85,
      "priority": "recommended"
    }
  ],
  "skills": [
    {
      "skill": "Manual Water Filtration",
      "reason": "Learning to use gravity filters and chemical purification to ensure kidney-safe water for Alport Syndrome.",
      "priority": "critical"
    },
    {
      "skill": "Psychological First Aid",
      "reason": "Techniques to de-escalate panic attacks and manage chronic anxiety without professional intervention.",
      "priority": "critical"
    },
    {
      "skill": "Non-Electric Thermal Management",
      "reason": "Using 'tent-in-a-room' techniques and secondary heat sources safely to prevent hypothermia.",
      "priority": "important"
    }
  ],
  "simulation": [
    {
      "day": "1",
      "title": "The Black Start",
      "narrative": "The pulse occurs. **Electronics fail instantly.** The immediate priority is calming the household and filling all available vessels (tubs, sinks) with water before line pressure drops.\n\n> **Critical:** Your home must transition from modern residence to self-sustaining fortress.\n\n- First challenge: Information blackout\n- Second challenge: Municipal water pressure failing",
      "keyActions": [
        "Immediately place essential medical electronics into Faraday protection",
        "Fill the bathtub and all water containers using remaining line pressure",
        "Conduct family meeting to explain 'No-Tech' protocol"
      ]
    },
    {
      "day": "2-3",
      "title": "The New Silence",
      "narrative": "The realization that the grid isn't coming back sets in. **You must establish a manual kitchen and sanitation station.**",
      "keyActions": [
        "Set up designated Sanitation Zone using two-bucket system",
        "Inventory all perishable food and prioritize freezer items"
      ]
    },
    {
      "day": "4-7",
      "title": "Community Assessment",
      "narrative": "Local stores are empty. You begin to see which neighbors are prepared and which are desperate. **Establish 'Gray Man' appearance** - don't advertise preparedness.",
      "keyActions": [
        "Black out windows at night to avoid attracting attention",
        "Begin identifying trustworthy neighbors for potential cooperation"
      ]
    },
    {
      "day": "8-14",
      "title": "First Week Transition",
      "narrative": "Initial shock wearing off. **Focus shifts to sustainability** and resource management.",
      "keyActions": [
        "Audit remaining water and food supplies",
        "Implement strict rationing protocols"
      ]
    },
    {
      "day": "15-21",
      "title": "Week 3: The New Normal",
      "narrative": "**Family rhythm established.** Focus on long-term sustainability and community building.",
      "keyActions": [
        "Begin small indoor herb/sprout garden for fresh nutrients",
        "Evaluate potential barter opportunities with trusted neighbors"
      ]
    },
    {
      "day": "22-30",
      "title": "Week 4: The 30-Day Wall",
      "narrative": "**Peak psychological fatigue period.** Routine is the only antidote to 'End of the World' feeling.",
      "keyActions": [
        "Review and adjust daily routines based on what's working",
        "Document lessons learned for family's mental health record"
      ]
    },
    {
      "day": "31-60",
      "title": "Month 2: The Lean Season",
      "narrative": "**Food stores depleting.** Transition to long-term staples (rice/beans). **New Jersey weather changing** - thermal management becomes critical.",
      "keyActions": [
        "Consolidate living quarters to one insulated 'warm room' to save fuel",
        "Adjust caloric intake based on activity levels"
      ]
    },
    {
      "day": "61-90",
      "title": "Month 3: Sustainability and Hope",
      "narrative": "**You have outlasted the initial chaos.** Your family has established a rhythm. Now looking toward long-term community rebuilding and potential trade.",
      "keyActions": [
        "Evaluate long-term fuel levels and adjust consumption patterns",
        "Document comprehensive lessons learned for future reference"
      ]
    }
  ],
  "nextSteps": [
    "**Immediate Action** - Purchase or build a Faraday cage and place a spare blood pressure cuff and battery-powered radio inside today",
    "**This Week** - Purchase 30 gallons of bottled water to serve as your immediate-access medical-grade supply",
    "**Medical Consultation** - Speak with your child's nephrologist about a 90-day emergency prescription refill",
    "**Anxiety Protocol** - Create a 'Panic Folder' containing printed grounding exercises and emergency plan"
  ]
}
```

## Critical Requirements

1. **Output ONLY valid JSON** - No markdown code fences (no ```json), no explanations outside JSON
2. **Use exact field names** - Case-sensitive (executiveSummary, not executive_summary)
3. **Bundle IDs must match exactly** - From the provided AVAILABLE BUNDLES list
4. **Enums must match exactly** - "HIGH" not "high", "essential" not "Essential"
5. **Simulation granularity** - Follow progressive detail requirements (individual days → small groups → weekly → monthly)
6. **Markdown in text fields** - Long-form text can contain markdown for beautiful display
7. **No HTML** - Only markdown syntax, never HTML tags
