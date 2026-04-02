## Overall Feelings <br>
* I had a smooth time going through the github actions tutorial
* I think it's very convenient that it is already a part of every repository you produce so you don't have to factor that in after the fact as you build and scale projects upwards
* It was easy enough to locate the steps within a job to see how they executed and if issues arose
* I wonder then if the VC for the build history is in itself another repo linked to this one or part of the same repo and just in its own sort of timeline

## YAML Config File Breakdown <br>
* Name: Name of the workflow
* run-name: Name of the specific execution/version of the workflow?
* on: This is the event that triggers a specified workflow
* jobs: This is the section that contains all the sequences (steps) that execute given the same runner
* runs-on: This is the runner that helps execute the job in question
* steps: List of each individual action that comprises a job; completing each step thus completes a job
* run: an action within a set of steps for a job