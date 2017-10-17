### Compose (Best practices)
```
const mapStateToProps = (state) => ({
    isClient: selectIsClient(state),
});

const enhanced = compose(
    withTranslate([TRANSLATIONS_GROUP]),
    connect(mapStateToProps),
);

export default enhanced(FooterLinkColumn);
```