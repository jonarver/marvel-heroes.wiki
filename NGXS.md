## Que es  NGXS?

NGXS es ​​un patrón de gestión de estado + biblioteca para Angular. Actúa como una única fuente de verdad para el estado de su aplicación.

NGXS sigue el modelo del patrón CQRS popularmente implementado en bibliotecas como Redux y NGRX, pero reduce el modelo mediante el uso de características modernas de TypeScript, como clases y decoradores.

## Instalación
Para comenzar, instale el paquete a través de npm:

```
npm i ngxs --S
```

uego en app.module.ts, importe el NgModule:

```javascript
import { NgModule } from '@angular/core';
import { NgxsModule } from 'ngxs';

@NgModule({
    imports: [
       NgxsModule.forRoot( [ HeroeState ])
    ]
})
```
## Implementación 
### 1- Crear un modelo

```javascript
export interface HeroesStateModel {
    posts: Heroe[];
  }
  
  export interface Heroe {
     id: string;
     name: string;
     description: string;
     modified: Date;
     thumbnail: Object;
     resourceURI: string;
     teamColor: string;
  }

  export interface listHeroes{
   beforePage:number
   count:number
   heroes:Heroe[]
   limit:number
   nextPage:number
   offset:number
   page:number
   total:number
   totalPages:number
  }

  export interface HeroeTeamColor {
   id: string;
   calor: string;
   
}
```
### 2- Crear una acción

```javascript
export class GetHeroe {
  static readonly type = '[Heroe] Get Heroes';
  constructor(public payload: { nameStartsWith?: string, page: number, limit:number }) { }
}
export class PostTeamColorHero {
  static readonly type = '[Heroe] Post Team Color Heroe';
  constructor(public payload: { id_heroe:string, color:string }) { }
}
export class PutTeamColorHero {
  static readonly type = '[Heroe] Put Team Color Heroe';
  constructor(public payload: { id_heroe:string, color:string }) { }
}
```
### 2- Crear el estado
```javascript
import { Injectable } from '@angular/core';
import { State, Action, StateContext, Selector } from '@ngxs/store';
import { GetHeroe,PostTeamColorHero,PutTeamColorHero } from './heroe.actions';
import { Heroe, HeroeTeamColor } from './heroe.model';
import { HeroesService } from '../../heroes.service'
import { tap } from 'rxjs/operators';

export class HeroeStateModel {
  public nextPage:number;
  public page:number;
  public beforePage:number;
  public limit:number;
  public total:number;
  public count:number;
  public offset:number;
  public totalPages:number;
  public heroes: Heroe[];
  public heroeTeamColor: {HeroeTeamColor:{}};
}

const defaults = {
  nextPage:0,
  page: 0,
  beforePage: 0,
  limit:0,
  total:0,
  count:0,
  offset:0,
  totalPages:0,
  heroeTeamColor: {HeroeTeamColor:{}},
  heroes: []
};

@State<HeroeStateModel>({
  name: 'heroe',
  defaults
})
@Injectable()

export class HeroeState {

   // Selectores
   @Selector()
   static heroe(state: HeroeStateModel) {
     return state;
   }
 
   constructor(private heroeService: HeroesService) { }

  @Action(GetHeroe)
  getPeople({ patchState }: StateContext<HeroeStateModel>, { payload }: GetHeroe) {
   console.log("pay",payload);   
    return this.heroeService.getHeroes(payload.page, payload.limit, payload.nameStartsWith).pipe(
      tap((resp) => {
        console.log("-----",resp);
        const {heroes, nextPage, page, beforePage, limit, total, count, offset, totalPages } = resp;
        patchState ({heroes, nextPage, page, beforePage, limit, total, count, offset, totalPages }) ;       
      })
    )
  }

  @Action(PostTeamColorHero)
  postTeamColorHero({ patchState }: StateContext<HeroeStateModel>, { payload }: PostTeamColorHero) {
    console.log("pay",payload); 
    return this.heroeService.postTeamColor({id_heroe: payload.id_heroe, color:payload.color}).pipe(
      tap((resp) => {
        console.log("-----",resp);
        const heroeTeamColor = resp;
        console.log("postTeamColorHero", resp);
         
      })
    )
  }

  @Action(PutTeamColorHero)
  putTeamColorHero({ patchState }: StateContext<HeroeStateModel>, { payload }: PutTeamColorHero) {
    console.log("pay",payload); 
    return this.heroeService.putTeamColor(payload.id_heroe, { color:payload.color}).pipe(
      tap((resp) => {
        console.log("-----",resp);
        const heroeTeamColor = resp;
       console.log("putTeamColorHero", resp);
         
      })
    )
  }
}

```
En este archivo esta integrado el manejo del estado integrado con los servicios.