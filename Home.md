eixo_queue
================================

Estructura dun Eixo::Queue::Job:
---------------------------------

- **id**: Job uuid 

- **queue**: Job associated queue

- **status**: [ WAITING | PROCESSING | FINISHED | ERROR ]

- **creation_timestamp**: Job register timestamp

- **start_timestamp**: Init execution timestamp

- **termination_timestamp**: Finish execution timestamp

- **args**: Job args

- **results**: Job results
  - *estado*: Execution [OK | KO]
  - *error*: If estado KO then details of error
  - *cod_error*: If estado KO, error code