# Rating Summary

A Streamlit prototype for turning leadership rubric scores into a prompt for written feedback. It groups criteria into critical thinking, creativity, collaboration and communication. Scores run from 1 (novice) to 4 (exemplary).

## Try it

The entry point is `app.py`. The current requirements omit Streamlit, and the script imports an older LangChain interface. With compatible dependencies installed, run `streamlit run app.py`.

Use fictional inputs. Change one score and compare the displayed prompt before and after. The app currently prints the prompt itself. The name and gender in that prompt are fixed examples, and the observations field is not yet incorporated. Use Reset to return the scores to 1.
