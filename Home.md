The SvelteKit application emits traces via OpenTelemetry SDKs. These traces flow to the OpenTelemetry Collector, which can enrich, process, or filter them (such as dropping healthcheck spans). The Collector exports clean, high-value telemetry to SigNoz, where they become visible in dashboards.

**Get started**

Clone the repo
Open your terminal in the project folder and run - 

```bash
docker-compose up -d --build
```

Alternatively, you can run the dockerize.sh script at the root of the project 
```bash
./dockerize.sh
```

**Behind the scenes** 

```mermaid
sequenceDiagram
    participant You
    participant Docker
    participant SvelteKit
    participant OpenTelemetry
    participant SigNoz
    
    You->>Docker: docker-compose up -d --build
    Docker->>SvelteKit: Building your website...
    Docker->>OpenTelemetry: Starting monitoring collector...
    Docker->>SigNoz: Setting up dashboard...
    SvelteKit->>You: ✅ Website ready at localhost:3000
    SigNoz->>You: ✅ Dashboard ready at localhost:3301
```

**Expected Output**

You should see something like:

```bash
Creating network "demo_signoz_default" with the default driver
Creating demo_signoz-clickhouse-1 ... done
Creating demo_signoz-otel-collector-1 ... done
Creating demo_signoz-svelte-app-1 ... done
Creating demo_signoz-signoz-query-service-1 ... done
Creating demo_signoz-signoz-frontend-1 ... done
```

***Common errors*** - 

* Make sure Docker Desktop is running
* Close other applications using ports 3000, 3301
* Try running docker-compose down first, then the up command again


**Congrats! Your monitoring is live** 

🖱️ Navigate between different pages
📝 Fill out forms or interact with components
⚡ Notice how fast everything loads
🔄 Refresh the page a few times

Behind the scenes: Every click, page load, and interaction is being recorded by OpenTelemetry and sent to SigNoz for analysis!