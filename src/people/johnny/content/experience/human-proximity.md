---
company: "Human Proximity"
logo: "/assets/logos/human-proximity.jpg"
place: "Irvine, CA"
start: "Oct. 2026"
end: "Present"
order: 1
roles:
  [
    {
      "title": "AI/ML Engineer",
      "start": "Oct. 2026",
      "end": "Present",
      "summary": "LLM matchmaking system for networking event attendees.",
      "stack":
        [
          "OpenAI API (GPT-4o-mini)",
          "Pinecone",
          "Embeddings",
          "LLM Evaluation",
          "Prompt Engineering",
        ],
      "bullets":
        [
          "Shipped an LLM matchmaking system (Pinecone retrieval, GPT-4o-mini reranking) used live at a 100+ person UCI networking event, building attendee profiles from speech or uploaded resumes.",
          "Raised first-pick match accuracy from 17.5% to 50.0% on a 40-tester synthetic test set by fixing how the app ranks people, so it stops favoring look-alike profiles over good matches.",
          "Built an LLM evaluation benchmark in Python tracking top-1 accuracy, MRR, latency, and cost with confidence intervals across simulated events and adversarial test cases.",
          "Cut cost per LLM ranking call about 20% by redesigning the prompt for shorter model responses.",
          "Built the connection requests screen (React, TypeScript) for an event networking app and the FastAPI endpoint for withdrawing a request, so a withdrawal can't delete a connection the other person just accepted.",
          "Protected an AI matchmaker from odd answers people typed at a live event by keeping their text separate from the AI's instructions (prompt injection guardrails), with match accuracy holding steady in testing.",
        ],
    },
  ]
---
