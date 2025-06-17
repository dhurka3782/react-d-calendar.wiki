### Troubleshooting

Common Issues
* **Styles not applied:** Ensure you `import react-d-calendar/dist/styles.css`.
* **Invalid dateFormat:** Use supported formats (`mm/dd/yyyy`, `dd/mm/yyyy`, etc.).
* **Performance issues:** Enable `showFixedNumberOfWeeks` for consistent rendering.

FAQ
* Q: How do I disable past dates?
> * A: Set `disableBeforeToday={true}` or use `disableDate` prop.
* Q: Can I use a custom calendar type?
> * A: Only `gregorian` is supported currently.