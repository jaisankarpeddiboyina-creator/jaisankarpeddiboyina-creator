
# 👋 Hi, I'm Jai Sankar

**Solo Developer & Creator of AILink SDK**  
*Building zero-overhead bridges between AI and existing software*

---

## 📊 Development Activity
[![Jai Sankar's github activity graph](https://github-readme-activity-graph.vercel.app/graph?username=jaisankarpeddiboyina-creator&bg_color=1a1b27&color=5c937c&line=389c6c&point=3dc488&area=true&hide_border=true)](https://github.com/jaisankarpeddiboyina-creator)

---

## 🚀 Current Focus: AILink SDK

I am building **AILink SDK**, a TypeScript SDK designed to integrate AI capabilities directly into existing applications without requiring any code modifications. 

Every other AI SDK makes you rewrite your code to fit their format. AILink works the other way — your existing functions stay exactly as they are. You register them once, and the AI can call them.

### 😤 The Problem vs. ✨ The Solution

If you've ever tried to give an AI access to your existing code using standard SDKs, you know the pain. You have to manually write JSON tool schemas and handlers. AILink eliminates this entirely.

<table>
<tr>
<th width="50%" align="left">❌ The Old Way</th>
<th width="50%" align="left">✅ The AILink Way</th>
</tr>
<tr>
<td>

```typescript
import OpenAI from 'openai';
const openai = new OpenAI();

// 1. Write tool definition manually
const tools = [{
  type: 'function',
  function: {
    name: 'checkStock',
    description: 'Check stock',
    parameters: {
      type: 'object',
      properties: {
        productId: { 
          type: 'string', 
          description: 'Product ID' 
        }
      },
      required: ['productId']
    }
  }
}];

// 2. Write handler to map AI 
//    calls to your actual function
async function executeTool(name, args) {
  if (name === 'checkStock') {
    return inventory.check(args.productId);
  }
  // repeat for every function
}

// 3. Make API call
const response = 
  await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ 
      role: 'user', 
      content: 'Check stock for laptop-001' 
    }],
    tools: tools
  });

// 4. Handle execution
const toolCall = 
  response.choices[0].message.tool_calls[0];
const result = await executeTool(
  toolCall.function.name, 
  JSON.parse(toolCall.function.arguments)
);
```

</td>
<td>

```typescript
import { AILink } from '@ailink/sdk';

// 1. Initialize AILink
const ai = new AILink({
  provider: 'groq',
  providerKey: process.env.GROQ_KEY!
});

// 2. Your existing function — untouched
async function checkStock({ productId }: { productId: string }) {
  return inventory.check(productId);
}

// 3. Register it once with AILink
ai.register('checkStock', checkStock, {
  description: 'Check how many units of a product are in stock',
  parameters: {
    type: 'object',
    properties: {
      productId: { 
        type: 'string', 
        description: 'Product ID to check' 
      }
    },
    required: ['productId']
  }
});

// 4. Run
const result = await ai.run(
  'How many units of laptop-001 are in stock?'
);
console.log(result.response);
// → "You have 45 units of laptop-001 in stock."
```

</td>
</tr>
</table>

### Core Innovations

**1. `ai.register()` — For Internal Logic**
Register any async function as an AI-callable tool. Your existing functions stay exactly as they are. The AI reads your description to decide when and how to call it.

**2. `ai.wrap()` — For External SDKs**
Use LangChain, Vercel AI SDK, or any other SDK without touching your existing code. `ai.wrap()` sits on top of any async function from any SDK. One line, any async function, zero changes to your existing code.

```typescript
// Your existing LangChain chain — not touching this
const chain = prompt.pipe(model).pipe(new StringOutputParser())

// Wrap it with AILink — one line, nothing changes
const wrapped = ai.wrap(chain.invoke.bind(chain), {
  toolName: 'ProductRagChain',
  role: 'admin'
})
```

**Why it matters:** No rewrites. No restructuring. Register once, your users talk to your app in natural language.

---

## 🛠️ Tech Stack
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)

---

## 🔥 Featured Project

### [AILink SDK](https://github.com/getailink/ailink-sdk)
**Zero-overhead AI integration for TypeScript/JavaScript applications**

![Version](https://img.shields.io/badge/version-0.3.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![TypeScript](https://img.shields.io/badge/TypeScript-98.3%25-blue)

**Key Capabilities:**
- ✅ **Zero-overhead integration** via `ai.register()` & `ai.wrap()`
- ✅ **Multi-provider support** (OpenAI, Claude, Groq, Gemini)
- ✅ **Role-based access control & Group filtering**
- ✅ **Session memory & Parallel tool execution**
- ✅ **Automatic fallback providers**

---

## 🎯 Engineering Philosophy

**The Problem:** Traditional AI integration requires rewriting existing code, building custom wrappers, and managing executors. This creates technical debt and maintenance overhead.

**The Solution:** AILink SDK provides a non-intrusive way to expose existing logic and external SDKs as AI-callable tools, preserving code integrity while enabling seamless AI integration.

**The Impact:** Organizations and developers can integrate AI into their systems without refactoring, drastically reducing development time while maintaining architectural stability.

---

## 📫 Contact & Collaboration
- **Email:** jaisankarpeddiboyina@gmail.com
- **GitHub:** [@jaisankarpeddiboyina-creator](https://github.com/jaisankarpeddiboyina-creator)
- **Project:** [AILink SDK](https://github.com/getailink/ailink-sdk)

---

## 💡 Technical Vision

> "The future of AI integration lies in non-intrusive, zero-overhead solutions that respect existing codebases while enabling seamless AI adoption. AILink SDK represents this paradigm shift—connecting AI to anything without creating an architectural mess."

---

## 🤝 Open to Collaboration

Interested in AI tooling, SDK development, or advancing AI integration patterns? I'm open to collaborating with engineers and researchers working on:

- AI infrastructure and tooling
- SDK design patterns
- Non-invasive integration technologies
- TypeScript/JavaScript developer tools

