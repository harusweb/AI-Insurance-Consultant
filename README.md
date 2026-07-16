# Mission 4 - AI Insurance Consultant

This repository contains a full-stack web application for an AI-powered insurance advisor. The project is designed to help users explore insurance options through a conversational interface powered by Claude on the backend.

## What This Project Does

Mission 4 combines a modern frontend experience with a backend service that processes insurance-related queries and returns intelligent responses. The app focuses on helping users understand common insurance products such as mechanical breakdown cover, comprehensive insurance, and third-party insurance.

## Main Components

- Frontend: a React and Vite application with a polished chat-based interface
- Backend: an Express server that exposes insurance-related API endpoints
- AI Integration: Anthropic Claude used to generate contextual insurance guidance
- Container Support: Docker Compose is included for running the app in a containerized setup

## Repository Structure

- mission4-backend/: backend service, API routes, controllers, and Claude integration
- mission4-frontend/: user interface and client-side app logic
- compose.yml: Docker Compose configuration for running the app
- MISSION.md: assignment details and project context

## Key Notes

- The frontend communicates with the backend through a dedicated API layer.
- The backend relies on environment configuration for API access and service settings.
- The project is structured as a team assignment and can be expanded with additional insurance scenarios and richer chat features.

## Purpose

This repository demonstrates a practical example of integrating AI into a web application for a domain-specific use case, with a clear separation between frontend, backend, and AI service logic.
