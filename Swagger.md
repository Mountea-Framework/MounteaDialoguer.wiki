```yaml
openapi: 3.0.0
info:
  title: Project Export API
  version: 1.0.0
  description: >-
    API for exporting project data, including categories, participants, dialogue
    rows, and related files.

paths:
  /export/project:
    get:
      summary: Export an entire project as a ZIP file
      description: >
        This endpoint allows you to export an entire project, including its dialogue, categories, 
        participants, dialogue rows, and related files. The project will be exported as a ZIP file. 
        You must provide the `projectGuid`, which uniquely identifies the project within the system.
      parameters:
        - name: projectGuid
          in: query
          required: true
          description: >
            Unique identifier for the project that you want to export. This GUID corresponds to a specific project.
          schema:
            type: string
      responses:
        '200':
          description: >
            The project was successfully exported as a ZIP file. The response body includes
            information about the project and its exported contents.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Project'
        '404':
          description: >
            The specified project could not be found. Make sure the `projectGuid` is correct and the project exists.
        '500':
          description: >
            There was an internal server error while processing the request. Please try again later.

components:
  schemas:
    Project:
      type: object
      properties:
        dialogueGuid:
          type: string
          description: Unique identifier for the dialogue
        dialogueName:
          type: string
          description: Name of the dialogue
        modifiedOnDate:
          type: string
          format: date-time
          description: Timestamp of the last modification
        categories:
          type: array
          items:
            $ref: '#/components/schemas/Category'
        participants:
          type: array
          items:
            $ref: '#/components/schemas/Participant'
        nodes:
          type: array
          items:
            $ref: '#/components/schemas/Node'
        edges:
          type: array
          items:
            $ref: '#/components/schemas/Edge'
        dialogueRows:
          type: array
          items:
            $ref: '#/components/schemas/DialogueRow'
    Category:
      type: object
      properties:
        name:
          type: string
          description: Name of the category
        parent:
          type: string
          description: Parent category identifier
    Participant:
      type: object
      properties:
        name:
          type: string
          description: Name of the participant
        category:
          type: string
          description: Identifier of the category the participant belongs to
    Node:
      type: object
      properties:
        id:
          type: string
          description: Unique identifier for the node
        data:
          type: object
          additionalProperties: true
    Edge:
      type: object
      properties:
        source:
          type: string
          description: Source node ID
        target:
          type: string
          description: Target node ID
    DialogueRow:
      type: object
      properties:
        id:
          type: string
          description: Unique identifier for the dialogue row
        text:
          type: string
          description: Dialogue text
        audioPath:
          type: string
          nullable: true
          description: Path to the audio file
        nodeId:
          type: string
          description: ID of the parent node of this row
        duration:
          type: number
          format: float
          description: Duration of the audio in seconds
```