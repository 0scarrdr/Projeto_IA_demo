# Projeto_IA_demo

[EN]
# IA_Project — Search Methods (2025)

This repository contains an Artificial Intelligence project. The goal is to implement and compare graph search algorithms to find routes between Portuguese cities and integrate optical character recognition (OCR) to associate number plates with actual routes.

## Objective

Develop a Python programme that can find and display routes between two cities in Portugal, using various search strategies (blind and heuristic), in addition to:

- Displaying the route found and the total distance travelled.
- Displaying information about the iterations performed by the algorithms.
- Associate each route with a registration number extracted by OCR from an image sent.
- Generate interactive maps with the route.

## Features

- Algorithms implemented:
- Uniform Cost Search
- Iterative Deepening / Limited DFS
    - Greedy Search — heuristic based on straight-line distance to Faro
- A* — combination of accumulated cost + heuristic

- OCR of number plates
- Generation of interactive maps.
- Simple web interface to choose origin, destination, algorithm and upload the number plate image.
    - Internal database with:
- `connections`: road distances between cities (graph)
- `direct_path`: straight-line distances to Faro (heuristic)
- `coordinates`: lat/long for each city

## Technologies / Dependencies

Main Python libraries used:
- Flask
- folium
- Pillow (PIL)
- pytesseract


[PT]

# IA_Projeto — Métodos de Procura (2025) 

Este repositório contém um projecto de Inteligência Artificial. O objectivo é implementar e comparar algoritmos de procura em grafos para encontrar caminhos entre cidades portuguesas e integrar reconhecimento ótico de caracteres (OCR) para associar matrículas a percursos reais.

## Objetivo

Desenvolver um programa em Python que consiga encontrar e apresentar caminhos entre duas cidades em Portugal, usando várias estratégias de procura (cegas e heurísticas), além de: 

- Apresentar o caminho encontrado e a distância total percorrida.
- Exibir informação sobre as iterações realizadas pelos algoritmos.
- Associar cada percurso a uma matrícula extraída por OCR a partir de uma imagem enviada.
- Gerar mapas interativos com o percurso.

## Funcionalidades

- Algoritmos implementados:
    - Custo Uniforme (Uniform Cost Search)
    - Aprofundamento Progressivo (Iterative Deepening / DFS limitada)
    - Procura Sôfrega (Greedy) — heurística baseada em distância em linha reta até Faro
    - A* — combinação de custo acumulado + heurística

    - OCR de matrículas
    - Geração de mapas interativos.
    - Interface web simples para escolher origem, destino, algoritmo e fazer upload da imagem da matrícula.
    - Base de dados interna com:
        - `conexoes`: distâncias rodoviárias entre cidades (grafo)
        - `caminho_direto`: distâncias em linha reta até Faro (heurística)
        - `coordenadas`: lat/long para cada cidade


## Tecnologias / Dependências

Principais bibliotecas Python usadas:
- Flask
- folium
- Pillow (PIL)
- pytesseract
