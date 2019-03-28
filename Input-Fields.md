1. Creamos un componente material-input en el modulo material.
```
`ng g c material/material-input --module material`
```
2. Creamos otro mat-expansion-panel para los input en el archivo material-demo.component.html
```
`<mat-expansion-panel expanded="true">
    <mat-expansion-panel-header>
        <mat-panel-title>Inputs</mat-panel-title>
    </mat-expansion-panel-header>

    <ed-material-input></ed-material-input>
</mat-expansion-panel>
`
3.En el archivo material-input-component.html creamos los input
`<h3>Input basicos</h3>
<div>
  <mat-form-field>
    <input matInput type="text" placeholder="Nombre">
  </mat-form-field>
</div>`
```
4.Dbemos de importar MatInputModule en el archivo material.module

## Prefijos y sufijos
5. Creamos otro input


