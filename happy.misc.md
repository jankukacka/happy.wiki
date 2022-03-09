# happy.misc

Miscellaneous functions which may be later transferred to a dedicated module.

---

### ensure_list(var):
Helping function for scenarios when variable (usually function parameter) is allowed to be an object or a list of objects. This returns canonical representation where even single objects are converted to a list containing a single object.

Taken from https://stackoverflow.com/a/1416677/2042751.