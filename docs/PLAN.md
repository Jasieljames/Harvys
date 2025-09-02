# Plan de aplicación de formación continua para residentes

## Objetivo
Proveer una plataforma donde especialistas y residentes con experiencia puedan ofrecer lecciones estructuradas que ayuden a la formación continua de médicos residentes y estudiantes de medicina.

## Roles de usuario
- **Especialista / Instructor:** crea y administra contenidos avanzados y supervisa las evaluaciones.
- **Residente avanzado:** puede impartir lecciones, responder preguntas y colaborar en la revisión de contenidos.
- **Residente junior / Estudiante:** consume las lecciones, realiza evaluaciones y lleva seguimiento de su progreso.

## Funcionalidades clave
1. Gestión de usuarios y roles con autenticación segura.
2. Lecciones con videos, documentos y cuestionarios interactivos.
3. Sistema de comentarios y foros para discusión de casos clínicos.
4. Evaluaciones formativas con retroalimentación inmediata.
5. Registro de progreso y certificación por módulos completados.
6. Notificaciones para nuevas lecciones o tareas pendientes.

## Stack tecnológico sugerido
- **Frontend:** React Native o Flutter para ofrecer una app multiplataforma.
- **Backend:** Node.js con Express o Django REST Framework para la API.
- **Base de datos:** PostgreSQL para datos estructurados y S3/Cloud Storage para archivos.
- **Autenticación:** JSON Web Tokens (JWT) y verificación de correo.

## Fases de desarrollo
1. **MVP:** autenticación básica y consumo de lecciones.
2. **Iteración 2:** evaluaciones interactivas y foros de discusión.
3. **Iteración 3:** notificaciones push y certificaciones.
