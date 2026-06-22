# AI-Personalized-Interview-Preparation-Platform

## Overview

AI Personalized Interview Preparation Platform is a Spring Boot based web application that helps students prepare for placements through skill assessments, resume analysis, personalized study roadmaps, mock interviews, analytics dashboard, and company readiness scoring.

## Features

* Secure Login & Registration using JWT Authentication
* Skill Assessment and Weak Topic Analysis
* Personalized Study Roadmap Generation
* Resume Upload and Analysis
* Mock Interview Module
* Company Readiness Score Calculation
* Dashboard Analytics and Progress Tracking
* REST API Based Architecture

## Tech Stack

* Java
* Spring Boot
* Spring Security
* JWT Authentication
* H2 Database
* Maven
* HTML, CSS, JavaScript
* REST APIs

## Run Locally

### Prerequisites

* Java 21+
* PowerShell

### Download Maven

```powershell
$MavenVersion = "3.9.16"
$ToolsDir = ".\.tools"
$MavenZip = "$ToolsDir\apache-maven-$MavenVersion-bin.zip"
$MavenUrl = "https://dlcdn.apache.org/maven/maven-3/$MavenVersion/binaries/apache-maven-$MavenVersion-bin.zip"

New-Item -ItemType Directory -Force -Path $ToolsDir
Invoke-WebRequest -Uri $MavenUrl -OutFile $MavenZip
Expand-Archive -Path $MavenZip -DestinationPath $ToolsDir -Force
```

### Run Application

```powershell
& ".\.tools\apache-maven-3.9.16\bin\mvn.cmd" -s ".\maven-settings.xml" spring-boot:run
```

### Open Application

```text
http://localhost:8080
```

## Project Modules

* Authentication & Authorization
* Dashboard Analytics
* Skill Assessment Engine
* Resume Analyzer
* Personalized Roadmap Generator
* Mock Interview System
* Readiness Score Engine

## Future Enhancements

* MySQL/PostgreSQL Integration
* Real LLM Integration (Gemini/OpenAI)
* Voice-based Mock Interviews
* Email Reminders
* Cloud Deployment
* Admin Dashboard

