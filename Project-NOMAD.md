* [Project NOMAD installation guide](https://github.com/kdaisho/Blog/wiki/Project-Nomad-installation-guide:-Kali-linux-edition)


```yml
nomad_ollama:
    image: ollama/ollama:latest
    container_name: nomad_ollama
    restart: unless-stopped
    volumes:
      - /opt/project-nomad/storage/ollama:/root/.ollama
    ports:
      - "11434:11434"
    networks:
      - nomad_network

  nomad_qdrant:
    image: qdrant/qdrant:latest
    container_name: nomad_qdrant
    restart: unless-stopped
    volumes:
      - /opt/project-nomad/storage/qdrant:/qdrant/storage
    networks:
      - nomad_network

  nomad_anythingllm:
    image: mintplexlabs/anythingllm:latest
    container_name: nomad_anythingllm
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - /opt/project-nomad/storage/anythingllm:/app/server/storage
    networks:
      - nomad_network

networks:
  nomad_network:
    external: true
```