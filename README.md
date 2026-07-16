# Onboarding Institucional

**Plataforma digital de integração, aprendizagem e acompanhamento de colaboradores em organizações de saúde.**

> Status: protótipo/MVP de portfólio. Não é um sistema oficial, homologado ou endossado por qualquer instituição citada no conteúdo demonstrativo.

## Visão geral

O projeto propõe uma experiência estruturada de onboarding institucional, reunindo conteúdos, trilhas de aprendizagem, quizzes, certificados, mensagens e acompanhamento de progresso em um único ambiente.

A solução foi desenhada para demonstrar como a integração de novos profissionais pode ser mais organizada, mensurável e acessível.

## Problema abordado

Processos tradicionais de integração podem apresentar:

- conteúdos distribuídos em diferentes canais;
- dificuldade para acompanhar a conclusão das etapas;
- baixa padronização entre turmas e áreas;
- pouca visibilidade sobre dúvidas e engajamento;
- dependência de controles manuais;
- ausência de uma jornada clara para o colaborador.

## Solução proposta

A plataforma organiza o onboarding em uma jornada digital com áreas para colaboradores e administradores.

### Experiência do colaborador

- autenticação e configuração de perfil;
- dashboard de progresso;
- grade de módulos;
- conteúdos institucionais;
- quizzes por tema;
- certificados;
- ranking e elementos de engajamento;
- histórico e mensagens;
- configurações pessoais.

### Gestão administrativa

- painel administrativo;
- gestão de usuários;
- acompanhamento de progresso;
- organização dos módulos;
- visão consolidada da participação.

## Módulos demonstrativos

O código contempla jornadas relacionadas a:

- boas-vindas;
- papel institucional no SUS;
- identidade e cultura organizacional;
- segurança do trabalho;
- benefícios;
- inovação;
- humanização;
- comunicação com RH;
- guias de conduta;
- sistemas institucionais.

Esses conteúdos devem ser tratados como demonstração e revisados antes de qualquer uso real.

## Tecnologias

- React;
- TypeScript;
- Vite;
- Firebase e Firebase Admin;
- React Router;
- Zustand;
- Framer Motion;
- Recharts;
- Tailwind CSS;
- PWA;
- geração de PDF e exportação XLSX.

## Arquitetura conceitual

```text
Usuário autenticado
        ↓
Perfil e regras de acesso
        ↓
Módulos, conteúdos e quizzes
        ↓
Registro de progresso
        ↓
Certificados, ranking e acompanhamento
        ↓
Painel administrativo e gestão de usuários
```

## Minha atuação

- concepção da experiência de onboarding;
- levantamento de necessidades do usuário;
- organização dos módulos e jornadas;
- desenho das áreas de colaborador e administrador;
- desenvolvimento frontend;
- integração com Firebase;
- criação de mecanismos de progresso, quizzes e certificados;
- documentação e evolução do MVP.

## Resultados esperados

- padronizar a integração de colaboradores;
- centralizar conteúdos e orientações;
- melhorar a rastreabilidade da aprendizagem;
- apoiar RH e gestores no acompanhamento;
- reduzir controles paralelos;
- tornar a experiência inicial mais clara e acolhedora.

Esses são resultados esperados do protótipo, não métricas institucionais comprovadas.

## Execução local

```bash
git clone https://github.com/Gustavovanci/onboarding-institucional.git
cd onboarding-institucional
npm install
npm run dev
```

A aplicação exige configuração própria do Firebase. Credenciais e identificadores de ambientes reais não devem ser versionados.

## Privacidade e uso responsável

- utilize apenas dados fictícios ou anonimizados;
- não publique cadastros reais de colaboradores;
- não inclua documentos institucionais restritos;
- proteja regras de acesso no backend e no banco;
- revise políticas de segurança antes de qualquer piloto;
- trate nomes e marcas institucionais apenas como contexto demonstrativo, quando autorizado.

## Próximos passos

- revisar e generalizar os conteúdos demonstrativos;
- adicionar testes automatizados;
- aprimorar permissões por perfil;
- documentar regras de progresso e certificação;
- criar dados sintéticos para demonstração;
- publicar screenshots sem dados pessoais;
- realizar avaliação de usabilidade.
