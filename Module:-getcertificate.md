## Overview

There is a requirement to make the mechanism for automatically issuing a completion certificate to an employee who completes the course's content _and_ scores 80% or better as a grade for the course's final quiz.

## Design Notes

>*NOTE:* This capability has not been implemented as yet

The module `getcertificate` is a customized event handler that listens for the integral **quizcomplete** event to occur. That event is always triggered whenever an employee submits a certification quiz.

On hearing the event, the handler will examine the quiz results, determining whether the quiz score is 80% or better. If it is, the event handler launches the _certificate_ plugin, which is the module that creates, presents and delivers a Course Completion Certificate to the employee.