En este tutorial se va trabajar con:
Como ejemplo para el filtro se consultará la Api de Clientes y se mostrará en un tabla con NgFor.
Además de la tabla como se presenta en el html del componente se agrega un input text para que el usuario escriba el filtro.
En este ejemplo se buscará por Nombre y por Teléfono.
NgNetCore/ClientApp/src/app/clientes/consulta/cliente-consulta.component.htmlNgNetCore/ClientApp/src/app/clientes/consulta/cliente-consulta.component.tspreviewOn Github
<div class="row">
  <div class="col-6">
    <input [(ngModel)]="listFilter" type="text" class="form-control" id="filterInput" placeholder="Type to filter">
  </div>
  <div class="col">
    <div *ngIf='listFilter' class="form-text text-muted">Filtered by: {{listFilter}}</div>
  </div>
</div>
<hr>

<table class="table table-striped" *ngIf='clientes && clientes.length'>
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">identificación</th>
      <th scope="col">Nombre </th>
      <th scope="col">Email</th>
      <th scope="col">Teléfono</th>
    </tr>
  </thead>
  <tbody>
    <tr *ngFor="let cliente of filteredClients; index as i" (click)="seleccionar(cliente)">
      <th scope="row">{{ i + 1 }}</th>
      <td>{{ cliente.identificacion }} </td>
      <td>{{ cliente.nombreCompleto }}</td>
      <td>{{ cliente.email  }}</td>
      <td>{{ cliente.telefono  }}</td>
    </tr>
  </tbody>
</table>
Embedded via github-embed
/////////////
NgBootstrap + Modales + Eventos
cliente-consulta-modal.component.htmlcliente-consulta-modal.component.tsOn Github
<div class="modal-header">
  <h4 class="modal-title">Consulta de Clientes</h4>
  <button type="button" class="close" aria-label="Close" (click)="activeModal.dismiss('Cross click')">
    <span aria-hidden="true">&times;</span>
  </button>
</div>
<div class="modal-body">
  <app-cliente-consulta (seleccionado)="actualizar($event)"></app-cliente-consulta>
</div>
<div class="modal-footer">
  <button type="button" class="btn btn-outline-dark" (click)="activeModal.close('Close click')">Cerrar</button>
</div>
