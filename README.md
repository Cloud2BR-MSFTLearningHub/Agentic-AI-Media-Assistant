# Demo: Zava Media AI Assistant <br/> Multi-Agent Architecture <br/> for Image & Video Processing - Overview

Last updated: 2026-12-06

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [Foundry Models sold directly by Azure](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/models-sold-directly-by-azure?view=foundry-classic&pivots=azure-openai&tabs=global-standard-aoai%2Cstandard-chat-completions%2Cglobal-standard#azure-openai-in-microsoft-foundry-models) - models available 
- [Timelines for Foundry Models](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/model-lifecycle-retirement?view=foundry-classic#timelines-for-foundry-models) - retirement dates
- [Azure OpenAI in Microsoft Foundry model deprecations and retirements](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/model-retirements?view=foundry-classic&tabs=text#current-models) - deprecation Date
- [Use model router for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/model-router?view=foundry-classic) - model-router LLMs
- [Model summary table and region availability](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/models-sold-directly-by-azure?view=foundry-classic&pivots=azure-openai&tabs=global-standard-aoai%2Cstandard-chat-completions%2Cglobal-standard#model-summary-table-and-region-availability) - table summary
- [Baseline architecture for an Azure Kubernetes Service (AKS) cluster](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks/baseline-aks)
- [Run your functions from a package file in Azure](https://learn.microsoft.com/en-us/azure/azure-functions/run-functions-from-deployment-package)
- [What is Microsoft Translator Pro?](https://learn.microsoft.com/en-us/azure/ai-services/translator/solutions/translator-pro/overview)
- [Model leaderboards in Microsoft Foundry portal (preview)](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/model-benchmarks?view=foundry-classic)
- [AI Leaderboards](https://llm-stats.com/) - general ref
- [How to Stream Agent Responses](https://learn.microsoft.com/en-us/semantic-kernel/frameworks/agent/agent-streaming?utm_source=copilot.com&pivots=programming-language-python)
- [How to enable Live Streaming over Direct Line for a Copilot Studio - deployed agent?](https://github.com/Microsoft/BotFramework-WebChat/issues/5628?utm_source=copilot.com)
- [Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/responses?view=foundry-classic&tabs=python-key)
- [Foundry Control Plane: Managing AI agents at scale | BRK202](https://www.youtube.com/watch?v=XjVj_qRwzVg)

</details>

> **Info: Demo scope**
> This reference demo combines two Foundry agents for conversational orchestration
> and vision analysis with code-based media processing. Terraform attempts to
> provision the infrastructure, agents, and application, but success depends on
> model access, quotas, local tools, permissions, and current API compatibility.
> It has not been redeployed as part of this documentation review.

> **Warning: Model lifecycle and deployment**
> As of December 6, 2026, the configured `gpt-4o` version `2024-08-06` is
> deprecated and scheduled to retire April 14, 2027. `FLUX.1-Kontext-pro` version
> 1 and `FLUX.2-pro` version 1 are scheduled to retire January 5 and January 20,
> 2027, respectively. Check the [current retirement schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule),
> availability and API compatibility for every configured model, including Sora,
> before deploying. Evaluate and test replacements; changing a model name alone
> does not ensure the application and APIs remain compatible.

> E.g 

<img width="1911" height="1080" alt="Zava Media AI Assistant interface" src="https://github.com/user-attachments/assets/b53017b9-4229-46b2-9759-b8aab8316b89" />

> **Info: Deployment duration**
> Deployment time varies with provisioning, builds, permissions, and quota.
>
> 1. Adjust [terraform.tfvars](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/terraform.tfvars) values.
> 2. Initialize Terraform with `terraform init`. [Learn more about the deployment process](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/README.md).
> 3. Review `terraform plan`, then apply only an approved plan. Provisioning can
>    fail or require further intervention.

## Deployment and reference guides

<div class="guide-grid">
  <a class="guide-card" href="https://cloud2br-msftlearninghub.github.io/Agentic-AI-Media-Assistant/deployment/terraform/">
    <span class="guide-card__label">Infrastructure</span>
    <h2>Terraform deployment template</h2>
    <p>Review the template files, required values, and deployment commands.</p>
  </a>
  <a class="guide-card" href="https://cloud2br-msftlearninghub.github.io/Agentic-AI-Media-Assistant/operations/troubleshooting/">
    <span class="guide-card__label">Operations</span>
    <h2>Troubleshooting guide</h2>
    <p>Resolve setup, authentication, permissions, provider, and state issues.</p>
  </a>
</div>

## Key Features

> **Warning: Regional deployment**
> - The checked-in `terraform.tfvars` configures Sweden Central and West US 3;
>   the screenshots below are historical examples that show East US.
> - Model versions, Global Standard capacity, regional availability and access
>   must be validated for the target subscription.

> For example East US \& Sweden Central:

| East US | Sweden Central | 
| --- | ---- | 
| <img width="1891" height="417" alt="East US model deployment configuration" src="https://github.com/user-attachments/assets/edee7ca9-5148-4ee0-b461-1b8960550226" /> | <img width="1892" height="478" alt="Sweden Central model deployment configuration" src="https://github.com/user-attachments/assets/92d00545-757a-462a-8bba-a42a1cbc5eff" /> |

- **Hybrid Agent Architecture**: 2 Azure AI Agents for chat-based orchestration + code-based orchestration for media processing
- **Configured Multi-Region Deployment**:
  - **Sweden Central**: 4 models + 2 agents
    - **Models**: model-router, GPT-4o, Sora, FLUX.1-Kontext-pro
    - **Agents**: `zava-media-orchestrator`, `vision-analyst`
  - **West US 3**: 1 model (no agents)
    - **Models**: FLUX.2-pro
- **2 Azure AI Agents** (chat-based via Responses API):
  - **`zava-media-orchestrator`**: Central request router using `model-router`; the underlying model pool changes over time.
  - **`vision-analyst`**: Object detection and coordinate analysis using `GPT-4o` chat model with vision (provides JSON coordinates via HTTPS). ~ `Analyzes images to detect objects and return bounding box coordinates as JSON. Application code handles actual image manipulation (cropping, resizing, etc.) using the provided coordinates.`
- **Code-Based Orchestration** for generation tasks:
  - **Video Generation**: Direct calls to `Sora` (Sweden Central). ~ `Video generation model (not used by agents, called directly via code)`
  - **Image Generation**: Direct calls to `FLUX.1-Kontext-pro` (Sweden Central) and `FLUX.2-pro` (West US 3).
- **OSS Baseline (Open-Source)**: Includes an in-app OSS baseline with optional Diffusers worker on Azure (AKS or `oss_azure_worker_url_override`) for more realistic output with open source libraries.
- **Real-Time Image Processing**: Upload or paste images directly into the chat for immediate agent action
- **Real MSFT Foundry Agents**: Integrates with **MSFT Foundry** to create and host persistent agents across multiple projects
- **Automated deployment attempt**: Terraform uses local scripts to provision and configure components; validate each stage and troubleshoot failures.
- **Advanced Task Coordination**: Inter-agent task delegation (e.g., "Crop this, then change background, then add text")
- **Dynamic Configuration**: All settings managed via [terraform.tfvars](https://github.com/Cloud2BR-MSFTLearningHub/Agentic-AI-Media-Assistant/blob/main/terraform-infrastructure/terraform.tfvars) - `no code changes needed, just add your values here`

## Architecture Overview

> **Info: Agent model boundary**
> In this implementation, the two configured agents use chat-capable models;
> image and video generation are called separately from application code. This
> describes the demo, not a limitation of all Foundry agents or models.

### How it works

1. **Orchestrator Agent** (model-router - chat model) receives user requests and routes appropriately.
2. **Vision Analyst Agent** (GPT-4o - chat model with vision) can analyze images in chat and provide object-detection coordinates as JSON.
3. **Code orchestration** calls generation models directly:
   - Video generation (Sora - not an agent, direct API call).
   - Image generation (FLUX.1-Kontext-pro - not an agent, direct API call).
4. **Key distinction**:
   - **Agents = chat models** (model-router, GPT-4o) for conversation and analysis.
   - **Code = generation models** (Sora, FLUX) for creating videos and images.
   - The configured GPT-4o chat deployment analyzes images; generation uses separate calls.

> **Warning: Azure quota and model availability**
> Model access, deployment type, region, capacity, and quota vary by model and subscription. A quota increase alone does not grant access to an unavailable or retired model. See [model availability](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) and the retirement schedule above.

## Architecture

```mermaid
graph TD
    User[User] <--> UI[Media Studio UI]
    UI <--> App[FastAPI Application]
    
    App <--> Orchestrator[zava-media-orchestrator<br/>Model Router Chat Model<br/>Sweden Central]
    App <--> Vision[vision-analyst<br/>GPT-4o Chat + Vision<br/>Object Detection & Coordinates<br/>Sweden Central]
    
    App <--> CodeOrch[Code-Based Orchestration]
    
    CodeOrch --> Sora[Sora<br/>Video Generation<br/>Sweden Central]
    CodeOrch --> FLUX1[FLUX.1-Kontext-pro<br/>Image Generation<br/>Sweden Central]
    CodeOrch --> FLUX2[FLUX.2-pro<br/>Image Generation<br/>West US 3]
    
    subgraph "Azure AI Agents - Chat Models Only"
        Orchestrator
        Vision
    end
    
    subgraph "Sweden Central - Generation Models"
        Sora
        FLUX1
    end
    
    subgraph "West US 3 - Generation Models"
        FLUX2
    end
```

> **Architecture Distribution:**
>
> - **2 Azure AI Agents (Sweden Central)**: `zava-media-orchestrator` (model-router), `vision-analyst` (GPT-4o)
> - **Configured generation models**: Sora, FLUX.1-Kontext-pro (Sweden Central), FLUX.2-pro (West US 3)
> - **Key**: The demo configures its agents with chat-capable models.

## What Happens Under the Hood?

> The configuration is intended to perform the following sequence. Actual results
> depend on prerequisites and successful provisioning; inspect the plan and logs.

1. **Infrastructure Provisioning**:
   - Creates a resource group, two Foundry projects (Sweden Central and West US 3), Key Vault, Storage Account, and Container Registry (ACR)
   - **Multi-Region Model Deployment**:
     - **Sweden Central (4 models)**:
       - **Model Router** (orchestrator; model pool changes over time)
       - **GPT-4o** (Vision and cropping tasks)
       - **Sora** (Native video generation)
       - **FLUX.1-Kontext-pro** (Document processing and contextual understanding)
     - **West US 3 (1 model)**:
       - **FLUX.2-pro** (Background generation, thumbnail creation, artistic image manipulation)
   - The supplied model settings request **GlobalStandard** where configured; availability is not guaranteed.
   - The template also enables the ACR admin account and stores a storage account
     connection string in Key Vault. Treat Terraform state and secrets as sensitive;
     review identity, network, and access settings before deployment.

2. **Automated Agent Creation**:
   - Terraform runs local automation to create the configured agents
   - Installs the `azure-ai-projects` SDK and connects to MSFT Foundry projects in both regions
   - Creates specialized media processing agents:
     - **Sweden Central**: `zava-media-orchestrator`, `vision-analyst`
     - **West US 3**: No agents configured (models accessed directly via code)
   - Automatically stores agent IDs in Azure Key Vault for secure access with region prefixes
   - Web app retrieves agent configuration from Key Vault automatically
   - Validate agent creation and configuration after the apply.

3. **Application Deployment**:
   - Builds the Docker container in the cloud (ACR Build)
   - Configures the Azure Web App with the generated Agent IDs and Managed Identity
   - Deploys the container and restarts the app

## Verification

> After deployment completes, verify the system:

1. **Check the Web App**:
   - The Terraform output will provide the `application_url`
   - Visit `https://<your-app-name>.azurewebsites.net`
   - You should see the Zava Media AI interface
    
       <div class="media-video">
         <video controls preload="metadata">
           <source src="https://github.com/user-attachments/assets/9422d50b-a2ca-4ae4-bf01-ab3090d60313" type="video/mp4">
           Your browser does not support embedded video. <a href="https://github.com/user-attachments/assets/9422d50b-a2ca-4ae4-bf01-ab3090d60313">Open the deployed assistant walkthrough</a>.
         </video>
         <p>Deployed assistant walkthrough.</p>
       </div>

2. **Verify Agent Architecture**:
   - Go to the [MSFT Foundry Portal](https://ai.azure.com)
   - Check **Sweden Central Project** -> **Build** -> **Agents**:
     - Should see: `zava-media-orchestrator` and `vision-analyst`
   - Check **West US 3 Project**:
     - No agents are configured there; FLUX.2-pro is accessed directly via code.
   - **Agent IDs are automatically stored in Azure Key Vault** with region prefixes and retrieved by the web app

3. **Test Processing**: For example:
  
    - **Chat**: Ask for information "What is GitHub Copilot?" 

        | | | 
        | --- | --- |
        | <img width="1917" height="1087" alt="Chat response example in the assistant" src="https://github.com/user-attachments/assets/f314af50-8dcb-4a0a-81e7-549bb606f9e9" /> | <img width="1909" height="1088" alt="Assistant capability example" src="https://github.com/user-attachments/assets/0b227a3f-3645-4070-80a8-9d204169ce09" /> |
  
     - **Image Upload**: Upload an image and ask "Crop the main subject"
     - **Background**: "Change the background to a beach scene" (configured for West US 3)
     - **Thumbnail**: "Create a thumbnail with the text 'AMAZING'" (configured for West US 3)
     - **Multi-Step**: "Crop the car, put it on a race track background, and add the text 'SPEED' in red"
     - **Video**: 
     
         > Video of a bottle in different environments:
         
         <div class="media-video">
           <video controls preload="metadata">
             <source src="https://github.com/user-attachments/assets/9f76cc5b-17de-40af-b6c7-b00ed07f5871" type="video/mp4">
             Your browser does not support embedded video. <a href="https://github.com/user-attachments/assets/9f76cc5b-17de-40af-b6c7-b00ed07f5871">Watch the bottle-environments video</a>.
           </video>
           <p>Bottle-environments video.</p>
         </div>

         > "Generate a video of a Scottish terrier" (Sweden Central - Sora)

          <img width="1910" height="1081" alt="Sora video-generation result" src="https://github.com/user-attachments/assets/6d91b79f-2fbc-44be-a0cb-0b07337c79ee" />

         <div class="media-video">
           <video controls preload="metadata">
             <source src="https://github.com/user-attachments/assets/d882e712-e9c2-4674-ac3d-371b3cab5f8a" type="video/mp4">
             Your browser does not support embedded video. <a href="https://github.com/user-attachments/assets/d882e712-e9c2-4674-ac3d-371b3cab5f8a">Watch the Sora generation video</a>.
           </video>
           <p>Sora video-generation result.</p>
         </div>
         
    - **Document**: "Extract all text from this PDF" or "Summarize this document" (Sweden Central - FLUX.1-Kontext-pro)

