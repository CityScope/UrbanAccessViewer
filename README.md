> [!WARNING]
> **Archived project.** CityScope no longer maintains this repository or provides security updates. The code and documentation are here for reference. Review the dependencies before running the code.
>
> [Explore other CityScope projects](https://github.com/CityScope)

Create the venv and sync it with uv.

For launching the server:

```bash
uvicorn tile_server:app --reload --port 8000
```

For launching the streamlit app:

```bash
streamlit run main.py
```