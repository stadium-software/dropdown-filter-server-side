# Server-Side DropDown

A searchable DropDown component that fetches data from a Database or WebService

![](images/view.gif)

## Quick Start

1. Create the `ServerSideDropDown` and `ServerSideDropDownAssign` Global Scripts
2. Drag a `DropDown` Control to your page and add a unique class to the `Classes` property
4. Create a `Page Script` that accepts a `SearchString` parameter
5. Initialise the `DropDown` by dragging the `ServerSideDropDown` script into the `Page.Load` event handler and completing the input parameters
6. In the `Page Script`
   1. Fetch the filtered `DropDown` data using the `SearchString` input parameter
   2. Drag the `ServerSideDropDownAssign` script into the `Page Script` and complete the input parameters

## Version 
1.0 

## Application Setup
1. Check the *Enable Style Sheet* checkbox in the application properties

## ServerSideDropDown Global Script Setup
1. Create a Global Script called "ServerSideDropDown"
2. Add the input parameters below to the Global Script
   1. CallBackScript
   2. DropDownClassName
3. Drag a JavaScript action into the script
4. Add the Javascript below unchanged into the JavaScript code property
```javascript
/* Stadium Script version 1.0 https://github.com/stadium-software/dropdown-filter-server-side */

// Constants
const MODULE_ID = "stadium-dropdown-server-side-filter";
const RETRY_DELAY_MS = 100;
const DEBOUNCE_DELAY_MS = 1000;
const SELECTOR_PREFIX = ".";
const CONTAINER_CLASS = "dropdown-filter-container";

loadCSS();

const scope = this;
const callBackScript = ~.Parameters.Input.CallBackScript;
const classInput = ~.Parameters.Input.DropDownClassName;

// Validation
if (!callBackScript) {
    console.error("The CallBackScript parameter is required");
    return false;
}

if (!classInput) {
    console.error("The DropDownClassName parameter is required");
    return false;
}

// DOM Reference Setup
const className = `${SELECTOR_PREFIX}${classInput}`;
const ddContainers = document.querySelectorAll(className);

// Validate dropdown container
if (ddContainers.length === 0) {
    console.error(`The class '${className}' is not assigned to any DropDown`);
    return false;
}

if (ddContainers.length > 1) {
    console.error(`The class '${className}' is assigned to multiple DropDowns. Every filterable DropDown must have a unique classname`);
    return false;
}

const ddContainer = ddContainers[0];
const dd = ddContainer.querySelector("select");

if (!dd) {
    console.error(`No select element found in dropdown container`);
    return false;
}

// Initialize container
let container = ddContainer.querySelector(`.${CONTAINER_CLASS}`);
if (container) {
    container.remove();
}

container = document.createElement("div");
container.classList.add(CONTAINER_CLASS);
ddContainer.appendChild(container);

// Utility Functions
const getObjectName = (obj) => {
    let objname = obj.id.replace("-container", "");
    while ((objname.match(/_/g) || []).length > 0 && !scope[`${objname}Classes`]) {
        const arrNameParts = objname.split(/_(.*)/s);
        objname = arrNameParts[1];
    }
    return objname;
};

const getDMValues = (ob, property) => {
    const obname = getObjectName(ob);
    return scope[`${obname}${property}`];
};

const wait = (milliseconds) => new Promise((resolve) => setTimeout(resolve, milliseconds));

// Create input UI elements
const inputContainer = document.createElement("div");
inputContainer.classList.add("dropdown-filter-input-container");

const input = document.createElement("input");
input.classList.add("form-control", "dropdown-filter-input");

const placeholderText = getDMValues(ddContainer, "Hint");
if (placeholderText) {
    input.setAttribute("placeholder", placeholderText);
}

const inputClear = document.createElement("div");
inputClear.classList.add("dropdown-filter-clear");
inputClear.setAttribute("role", "button");
inputClear.setAttribute("tabindex", "0");

// Event handler for clear button
const handleClearClick = () => {
    resetDropDown();
};

inputClear.addEventListener("click", handleClearClick);
inputClear.addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        resetDropDown();
    }
});

inputContainer.appendChild(input);
inputContainer.appendChild(inputClear);
container.appendChild(inputContainer);

// Script caller concurrency
let calling = false;
const scriptCaller = async () => {
    if (!calling) {
        calling = true;
        try {
            await scope[callBackScript](input.value);
            inputContainer.classList.remove("looking-up");
            calling = false;
            return true;
        } catch (error) {
            console.debug(`Script caller error:`, error.message);
            calling = false;
            return wait(RETRY_DELAY_MS).then(() => scriptCaller());
        }
    }
};

// Debounce implementation
const createDebounce = () => {
    let timer = 0;
    return function (callback, ms) {
        inputContainer.classList.add("looking-up");
        clearTimeout(timer);
        timer = setTimeout(callback, ms);
    };
};

const delay = createDebounce();

// Reset dropdown to initial state
const resetDropDown = () => {
    if (input.value === "") {
        return;
    }
    
    input.value = "";
    input.focus();
    inputClear.classList.remove("show-inline-grid");
    
    const emptySet = ddContainer.querySelector(".dropdown-filter-empty-set");
    if (emptySet) {
        emptySet.remove();
    }
    
    const optionsContainer = ddContainer.querySelector(".dropdown-filter-options-container");
    if (optionsContainer) {
        optionsContainer.remove();
    }
};

// Load CSS
function loadCSS() {
    if (document.getElementById(MODULE_ID)) {
        return;
    }
    
    const cssMain = document.createElement("style");
    cssMain.id = MODULE_ID;
    cssMain.type = "text/css";
    cssMain.textContent = `
.drop-down-container:has(.dropdown-filter-container) {
    position: relative;
    .dropdown-filter-container {
        display: none;
        position: absolute;
        z-index: 10;
        top: 0;
        left: 0;
        min-width: calc(100% - var(--CONTROL-CONTAINER-RIGHT-PADDING, 1.6rem));
        box-shadow: rgba(0, 0, 0, 0.07) 0 0.1rem 0.1rem, rgba(0, 0, 0, 0.07) 0 0.2rem 0.2rem, rgba(0, 0, 0, 0.07) 0 0.4rem 0.4rem, rgba(0, 0, 0, 0.07) 0 0.8rem 0.8rem, rgba(0, 0, 0, 0.07) 0 1.6rem 1.6rem;
        background-color: var(--dropdown-filter-background-color, var(--BODY-BACKGROUND-COLOR));
        border: 1px solid var(--dropdown-filter-border-color, var(--FORM-CONTROL-BORDER-COLOR));
    }
    .dropdown-filter-container.show {
        display: block;
    }
    .dropdown-filter-options-container {
        display: flex;
        max-height: var(--dropdown-filter-height, 20rem);
        flex-direction: column;
        overflow-y: auto;
    }
    .dropdown-filter-input-container {
        position: relative;
        border: 2px solid transparent;
    }
    .dropdown-filter-input {
        width: 100%;
        height: calc(100% - 4px);
        border: 0;
        background-color: var(--FORM-CONTROL-BACKGROUND-COLOR);
    }
    .dropdown-filter-clear {
        display: none;
        position: absolute;
        top: 0;
        right: 0;
        height: 100%;
        width: 3.8rem;
        cursor: pointer;
        place-items: center;
    }
    .dropdown-filter-clear:after {
        content: "";
        height: 24px;
        width: 24px;
        background-color: var(--dropdown-filter-even-option-background-color, var(--DARK-GREY));
        mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1em' height='1em' viewBox='0 0 24 24'%3E%3Cpath fill='currentColor' d='M18.36 19.78L12 13.41l-6.36 6.37l-1.42-1.42L10.59 12L4.22 5.64l1.42-1.42L12 10.59l6.36-6.36l1.41 1.41L13.41 12l6.36 6.36z'/%3E%3C/svg%3E");
        mask-repeat: no-repeat;
        mask-position: center;
        mask-size: contain;
    }
    .looking-up {
        --border-size: 0.2rem;
        border: var(--border-size) solid transparent;
        animation: rotate 4s linear infinite, opacityChange 3s infinite alternate;
        border-image: conic-gradient(from var(--angle),
                transparent 0deg 90deg,
                transparent 90deg 180deg,
                transparent 180deg 270deg,
                var(--MAIN-THEME-COLOR) 270deg 360deg) 1 stretch;
        background: rgb(var(--FORM-CONTROL-BACKGROUND-COLOR) / var(--opacity));
        .dropdown-filter-clear:after {
            animation-name: spin;
            animation-duration: 2s;
            animation-iteration-count: infinite;
            animation-timing-function: linear;
        }
        
    }
    .dropdown-filter-option {
        cursor: pointer;
        padding: var(--dropdown-filter-option-topbottom-padding, 0.6rem) var(--dropdown-filter-option-rightleft-padding, 1.2rem);
        white-space: nowrap;
    }
    .dropdown-filter-option:first-child {
        border-top: 1px solid var(--dropdown-filter-border-color, var(--FORM-CONTROL-BORDER-COLOR));
    }
    .dropdown-filter-option:nth-child(even of :not(.hide)) {
        background-color: var(--dropdown-filter-odd-option-background-color, var(--LIGHT-GREY));
    }
    .dropdown-filter-option:hover,
    .dropdown-filter-option:nth-child(even of :not(.hide)):hover {
        background-color: var(--dropdown-filter-option-hover-background-color, var(--DARKER-GREY, #f9f9f9));
    }
    .dropdown-filter-option.hide,
    .option-hint.hide {
        display: none;
    }
    .show-inline-grid {
        display: inline-grid;
    }
    .dropdown-filter-empty-set {
        cursor: default;
        user-select: none;
        pointer-events: none;
        &:hover {
            background-color: transparent;
        }
    }
}
@keyframes spin {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(360deg);
    }
}
html {
    min-height: 100%;
    font-size: 62.5%;
}
@property --opacity {
    syntax: "<number>";
    initial-value: 0.5;
    inherits: false;
}

@property --angle {
    syntax: "<angle>";
    initial-value: 0deg;
    inherits: false;
}

@keyframes opacityChange {
    to {
        --opacity: 1;
    }
}

@keyframes rotate {
    to {
        --angle: 360deg;
    }
}
    `;
    
    document.head.appendChild(cssMain);
}

// Event Listeners with error handling
const handleInputBlur = () => {
    try {
        if (input.value === "") {
            resetDropDown();
        }
    } catch (error) {
        console.error("Error in blur handler:", error);
    }
};

const handleInputPaste = () => {
    try {
        scriptCaller();
    } catch (error) {
        console.error("Error in paste handler:", error);
    }
};

const handleInputKeyup = () => {
    try {
        if (input.value !== "") {
            delay(scriptCaller, DEBOUNCE_DELAY_MS);
            inputClear.classList.add("show-inline-grid");
        } else {
            inputContainer.classList.remove("looking-up");
        }
    } catch (error) {
        console.error("Error in keyup handler:", error);
    }
};

const handleDropdownMousedown = (e) => {
    try {
        e.preventDefault();
        container.classList.toggle("show");
        input.focus();
    } catch (error) {
        console.error("Error in dropdown mousedown handler:", error);
    }
};

const handleDocumentClick = (e) => {
    try {
        if (!e.target.closest(className)) {
            container.classList.remove("show");
            resetDropDown();
        }
    } catch (error) {
        console.error("Error in document click handler:", error);
    }
};

input.addEventListener("blur", handleInputBlur);
input.addEventListener("paste", handleInputPaste);
input.addEventListener("keyup", handleInputKeyup);
dd.addEventListener("mousedown", handleDropdownMousedown);
document.body.addEventListener("click", handleDocumentClick);

// Cleanup function for reinitialization
window.cleanupDropdownFilter = () => {
    input.removeEventListener("blur", handleInputBlur);
    input.removeEventListener("paste", handleInputPaste);
    input.removeEventListener("keyup", handleInputKeyup);
    dd.removeEventListener("mousedown", handleDropdownMousedown);
    document.body.removeEventListener("click", handleDocumentClick);
    inputClear.removeEventListener("click", handleClearClick);
};
```

## ServerSideDropDownAssign Global Script Setup
1. Create a Global Script called "ServerSideDropDownAssign"
2. Add the input parameters below to the Global Script
   1. DropDownClassName
   2. Options
3. Drag a JavaScript action into the script
4. Add the Javascript below unchanged into the JavaScript code property
```javascript
/* Stadium Script version 1.0 https://github.com/stadium-software/dropdown-filter */

// Constants
const SELECTOR_PREFIX = ".";
const CONTAINER_CLASS = "dropdown-filter-container";

const scope = this;
const options = ~.Parameters.Input.Options;
const classInput = ~.Parameters.Input.DropDownClassName;

// Validation
if (!Array.isArray(options)) {
    console.error("The Options parameter must contain a list of options consisting of text and value properties ('[{\"text\":\"optiontext\"},{\"value\":\"optionvalue\"}]'");
    return false;
}

if (!classInput) {
    console.error("The DropDownClassName parameter is required");
    return false;
}

// DOM Reference Setup
const className = `${SELECTOR_PREFIX}${classInput}`;
const ddContainers = document.querySelectorAll(className);

// Validate dropdown container
if (ddContainers.length === 0) {
    console.error(`The class '${className}' is not assigned to any DropDown`);
    return false;
}

if (ddContainers.length > 1) {
    console.error(`The class '${className}' is assigned to multiple DropDowns. Every filterable DropDown must have a unique classname`);
    return false;
}

const ddContainer = ddContainers[0];

// DOM Element References with null safety
const inputElement = ddContainer.querySelector(".dropdown-filter-input-container input");
const inputClearElement = ddContainer.querySelector(".dropdown-filter-clear");
const selectElement = ddContainer.querySelector("select");
const containerElement = ddContainer.querySelector(`.${CONTAINER_CLASS}`);

// Validate required elements
if (!inputElement || !selectElement || !containerElement) {
    console.error("Required dropdown elements not found");
    return false;
}

const changeEvent = new Event("change", { bubbles: true });

// Utility Functions
const getObjectName = (obj) => {
    let objname = obj.id.replace("-container", "");
    while ((objname.match(/_/g) || []).length > 0 && !scope[`${objname}Classes`]) {
        const arrNameParts = objname.split(/_(.*)/s);
        objname = arrNameParts[1];
    }
    return objname;
};

const setDMValues = async (ob, property, value) => {
    const obname = getObjectName(ob);
    scope[`${obname}${property}`] = value;
};

const validateOption = (option) => {
    if (!option || typeof option !== 'object') {
        return false;
    }
    return 'value' in option && 'text' in option;
};

// Select option handler
const selectOption = (e) => {
    try {
        const optionElement = e.target.closest(".dropdown-filter-option");
        if (!optionElement) {
            return;
        }

        const value = optionElement.getAttribute("value");
        selectElement.value = value;
        
        const hintOption = selectElement.querySelector(".option-hint");
        if (hintOption) {
            hintOption.classList.add("hide");
        }
        
        selectElement.classList.remove("select-option-hint");
        containerElement.classList.remove("show");
        selectElement.dispatchEvent(changeEvent);
        resetDropDown();
    } catch (error) {
        console.error("Error selecting option:", error);
    }
};

// Reset dropdown to initial state
const resetDropDown = () => {
    try {
        inputElement.value = "";
        inputElement.focus();
        inputClearElement?.classList.remove("show-inline-grid");
        
        const emptySet = ddContainer.querySelector(".dropdown-filter-empty-set");
        if (emptySet) {
            emptySet.remove();
        }
        
        const optionsContainer = ddContainer.querySelector(".dropdown-filter-options-container");
        if (optionsContainer) {
            optionsContainer.remove();
        }
    } catch (error) {
        console.error("Error resetting dropdown:", error);
    }
};

// Populate options using event delegation
const populateFilterOptions = async () => {
    try {
        const inputContainer = ddContainer.querySelector(".dropdown-filter-input-container");
        if (inputContainer) {
            inputContainer.classList.remove("looking-up");
        }

        let optionsContainer = ddContainer.querySelector(".dropdown-filter-options-container");
        if (optionsContainer) {
            optionsContainer.remove();
        }

        optionsContainer = document.createElement("div");
        optionsContainer.classList.add("dropdown-filter-options-container");
        optionsContainer.setAttribute("role", "listbox");

        if (options && options.length > 0) {
            // Validate all options before rendering
            const validOptions = options.filter(validateOption);
            
            if (validOptions.length === 0) {
                console.warn("No valid options provided");
                const emptyOption = document.createElement("div");
                emptyOption.classList.add("dropdown-filter-option", "dropdown-filter-empty-set");
                emptyOption.setAttribute("role", "option");
                emptyOption.textContent = "No valid options";
                optionsContainer.appendChild(emptyOption);
            } else {
                // Use fragment for better performance with many options
                const fragment = document.createDocumentFragment();
                
                validOptions.forEach((option, index) => {
                    const optionElement = document.createElement("div");
                    optionElement.classList.add("dropdown-filter-option");
                    optionElement.setAttribute("value", option.value);
                    optionElement.setAttribute("role", "option");
                    optionElement.setAttribute("data-index", index);
                    optionElement.textContent = option.text;
                    
                    fragment.appendChild(optionElement);
                });
                
                optionsContainer.appendChild(fragment);
            }
        } else {
            const emptyOption = document.createElement("div");
            emptyOption.classList.add("dropdown-filter-option", "dropdown-filter-empty-set");
            emptyOption.setAttribute("role", "option");
            emptyOption.textContent = "No matches found";
            optionsContainer.appendChild(emptyOption);
        }

        // Use event delegation instead of individual listeners
        optionsContainer.addEventListener("click", selectOption);
        
        containerElement.appendChild(optionsContainer);
        await setDMValues(ddContainer, "Options", options);
    } catch (error) {
        console.error("Error populating filter options:", error);
    }
};

// Initialize - define function first, then call it
await populateFilterOptions();

// Cleanup function for reinitialization
window.cleanupDropdownFilterAssign = () => {
    const optionsContainer = ddContainer.querySelector(".dropdown-filter-options-container");
    if (optionsContainer) {
        optionsContainer.removeEventListener("click", selectOption);
    }
};
```

## DropDown Setup
1. Drag a `DropDown` Control to the page
2. Add a unique classname of your choice to the `DropDown` classes property (e.g. server-side-dropdown)
3. Note: If multiple searchable dropdowns are shown on one page, each `DropDown` must have a unique classname

## Page Script Setup
1. Create a `Script` under the Page with any name you prefer (e.g. FetchOptions)
2. Add an input parameter called `SearchString` to the script

![](images/PageScriptInputParameters.png)

3. In the script, use the `SearchString` in a Database query or WebService call to fetch values for the DropDown (the filtering logic must be into your query or API operation)
4. Drag the `ServerSideDropDownAssign` script to the script and provide the input parameters
   1. DropDownClassName: The unique classname you assigned to the DropDown (e.g. server-side-dropdown)
   2. Options: A List of options consisting of text and value properties to be assigned to the `DropDown`

Options Example:
```json
[
    {"text":"Shoe Polishing","value":"01"},
    {"text":"Tea Drinking","value":"02"},
    {"text":"Marching","value":"03"},
    {"text":"Opera Singing","value":"04"},
]
```

![](images/PageScript.png)

## Page.Load Event Setup
1. Drag the `ServerSideDropDown` script into the `Page.Load` event to initialise the `DropDown`
2. Provide values for the script input parameters
   1. CallBackScript: The name of the page script you added to your page (e.g. FetchOptions)
   2. DropDownClassName: The unique classname you assigned to the DropDown (e.g. server-side-dropdown)

![](images/PageLoad.png)

## Optional
Assign an initial set of Options to the DropDown using the `ServerSideDropDownAssign` script

![](images/InitialSet.png)

## CSS
Variables exposed in the [*filter-dropdown-server-side-variables.css*](filter-dropdown-server-side-variables.css) file can be used to customise the display.

1. Open the CSS file called [*filter-dropdown-server-side-variables.css*](filter-dropdown-server-side-variables.css) from this repo
2. Adjust the variables in the :root element as you see fit
3. Stadium 6.12+ users can comment out any variable they do not want to customise
4. Add the [*filter-dropdown-server-side-variables.css*](filter-dropdown-server-side-variables.css) to the "CSS" folder in the EmbeddedFiles (overwrite)
5. Paste the link tag below into the head property of your application (if you don't already have it there)

```html
<link rel="stylesheet" href="{EmbeddedFiles}/CSS/filter-dropdown-server-side-variables.css">
```

6. Add the file to the "CSS" inside of your Embedded Files in your application

## Upgrading Stadium Repos
Stadium Repos are not static. They change as additional features are added and bugs are fixed. Using the right method to work with Stadium Repos allows for upgrading them in a controlled manner.

How to use and update application repos is described here: [Working with Stadium Repos](https://github.com/stadium-software/samples-upgrading)